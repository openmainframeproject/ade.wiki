# How does ADE find unusual messages within an interval

ADE uses multiple statistical techniques (scorers) to identify unusual messages.  The default set of scorers (meta model)
shipped with ADE looks for messages which are

- rare
- appear much more frequently than expected in a time slice (interval)
- appear out of context
    - without messages that normally appear with that message
    - not when expected

The set of scorers, tuning parameters to control
the scorers and the order in which the scorers run forms a **"meta model"**.  When **train** is
run this meta model is calibrated to the specific set of systems and training period.
The default ADE meta model combines the results of these scorers into a **message anomaly score**.  

The "meta model" which is used to determine how unusual a message is 
are specified in the flowlayout.xml file.  The calibrated model is stored in the .bin and .ser
files.


_Based on testing using multiple Linux systems, the default meta model should define a reasonable
set of statistical techniques to detect unusual messages and intervals._

## Notes on statistical techniques provided with ADE

ADE identifies messages which are similar and assigns a key (message id) to every occurrence of similar
messages. This is done during parsing before the scorers are used to analyze message behavior.

The default scorers provided with ADE
can be found in the following 
directory: [directory containing scorers](https://github.com/openmainframeproject/ade/tree/master/ade-core/src/main/java/org/openmainframe/ade/scores).

The parameters which control the scorers are specified using Property Key. 

The results from any 
previous scorer are available to the current scorer.  A number of scorers used the results of
a previous scorer in their calculation. Further, some of the statistical 
techniques (scorers) require tuning parameters. 


## Scorers contained in default meta model provided with ADE

### Clustering - messages which occur together

ADE looks for message ids which appear together.  The assumption is that a set of message ids which occur
in a time slice specified by the analytics interval.  

ADE uses Tree Augmented Naive Bayesian to learn which 
message ids appear together (clustering).  This scorer assigns each message ids to a bucket and then moves the message ids
at random to increase the mutual information.  The movement of message ids between buckets continues
until either the maximum number of trial (maxTrials) or until moving message ids does not increase
the information captured (maxIdleTrials).  The process is repeated a specified number of times (numRuns) and the run
which captures the most information is used to define which message ids are grouped together.

ADE is initialized to use the square root of the number of buckets based on the number of message ids 
(numClustersSqrtNumMsgs, numClustersSqrtNumMsgsFactor). 
The clustering is allowed to create empty buckets(allowEmptyClusters), but after clustering completes these empty clusters and
clusters with a single message id are deleted.

The list of message ids that create a cluster is used to determine if the message id is occurring when expected.  When enough message ids
from a cluster (clusterContextFraction)  occurs during an interval, the cluster has fired and the message id is expected.  Message ids
that occur when expected have a message anomaly score of zero and do not impact overall interval score.

Here is the portion of the flowlayout.xml which controls clustering

```
<tns:ScoringSchema id="LINUX01" ScoredEntity="message">
      <tns:ScorerClass>ClusteringContextScore</tns:ScorerClass>
      <tns:ScorerProperty Key="numClustersSqrtNumMsgs" Value="true"/>
      <tns:ScorerProperty Key="numClustersSqrtNumMsgsFactor" Value="3"/>
      <tns:ScorerProperty Key="numRuns" Value="50"/>
      <tns:ScorerProperty Key="clusterContextFraction" Value="0.3"/>
      <tns:ScorerProperty Key="seed" Value="1"/>
      <tns:ScorerProperty Key="maxTrials" Value="100000"/>
      <tns:ScorerProperty Key="maxIdleTrials" Value="15000"/>
      <tns:ScorerProperty Key="minAppearThresh" Value="3"/>
      <tns:ScorerProperty Key="alpha" Value="0.1"/>
      <tns:ScorerProperty Key="minAverageInformationRatio" Value="2"/>
      <tns:ScorerProperty Key="allowEmptyClusters" Value="false"/>
      <tns:ScorerProperty Key="useTimelineForMutualInformation" Value="true"/>
      <tns:ScorerProperty Key="trace" Value="false"/>
    </tns:ScoringSchema>
```

### Bernoulli Scorer - How rare a message is

ADE uses the FullBernoulliClusterAwareScore to measure how frequently a message occurs.  During **train** ADE 
calculates the probability of a message id occurring during an interval.  The more likely a message id is to
occur in a time slice the lower the score, smaller contribution to the message anomaly score.  

If the message id has not been seen during training, it is assigned the largest score.
If a message is occurring in a cluster that has fired, the scorer returns zero.

ADE uses `<tns:DependsOn>LINUX01</tns:DependsOn>` to link the clustering and the frequency of a message.

Here is the portion of the flowlayout.xml which defines frequency

```
    <tns:ScoringSchema id="LINUX02" ScoredEntity="message">
      <tns:ScorerClass>FullBernoulliClusterAwareScore</tns:ScorerClass>
      <tns:ScorerProperty Key="ClusteringScorer" Value="ClusteringContextScore"/>
      <tns:ScorerProperty Key="FullProb" Value="true"/>
      <tns:DependsOn>LINUX01</tns:DependsOn>
    </tns:ScoringSchema>
```

### Periodicity - is the message id driven by automation

ADE assumes that message id which occurs at a periodic interval are not unusual. If they have a similar time delta / duration between
the occurrence of the message id, ADE assumes that the message is generated by automation.  As long as the automation generates the same
results, the message id is not defined as unusual.

ADE uses two scorer to determine if a message id is periodic.  

- The time when a message id occurs is captured by LastSeenLoggingScorerContinuous.
- LastSeenScorer determines
if the message has occurred when expected - expected duration between the occurrence of a message id. 
It uses k-means clustering to determine what is the normal duration(s) between the occurrence of the message id.

Here is the portion of the flowlayout.xml which controls periodicity

```

    <tns:ScoringSchema id="LINUX11" ScoredEntity="message">
      <tns:ScorerClass>LastSeenLoggingScorerContinuous</tns:ScorerClass>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX12" ScoredEntity="message">
      <tns:ScorerClass>LastSeenScorer</tns:ScorerClass>
      <tns:DependsOn>LINUX11</tns:DependsOn>
    </tns:ScoringSchema>
```	

### Expected Number of Messages occurring during the interval

ADE determines if the number of times a message id occurs within an interval is 
abnormal using the log normal distribution.  If a message occurs less than
expected, that does not effect the score.

Here is the portion of the flowlayout.xml which controls the log normal scorer

```
    <tns:ScoringSchema id="LINUX41" ScoredEntity="message">
      <tns:ScorerClass>LogNormalScore</tns:ScorerClass>
      <tns:ScorerProperty Key="baseScorer" Value="ClusteringContextScore"/>
      <tns:ScorerProperty Key="noPeneltyOnMean" Value="true"/>
    </tns:ScoringSchema>
```

### Combining Scorers

The default meta model uses two different scorers to consolidate the different scores:

- BestofTwoScorer
- AdeWeightedMessageAnomalyScorerLogNormal

The BestofTwoScorer combines the results of two scorers

```
   <tns:ScoringSchema id="LINUX21" ScoredEntity="message">
      <tns:ScorerClass>BestOfTwoScorer</tns:ScorerClass>
      <tns:ScorerProperty Key="firstScoreString" Value="FullBernoulliClusterAwareScore.logProb"/>
      <tns:ScorerProperty Key="secondScoreString" Value="LastSeenScorer.LogProbGivenLast"/>
      <tns:DependsOn>LINUX02</tns:DependsOn>
      <tns:DependsOn>LINUX12</tns:DependsOn>
    </tns:ScoringSchema>
``` 

AdeWeightedMessageAnomalyScorerLogNormal consolidates the results of four different scorers using
the severity of the message as a weight.  This default meta model assigned each message id the
same weight, since Linux logs do not have severity.
```
   <tns:ScoringSchema id="LINUX51" ScoredEntity="message">
      <tns:ScorerClass>AdeWeightedMessageAnomalyScorerLogNormal</tns:ScorerClass>
      <tns:ScorerProperty Key="baseScorer" Value="ClusteringContextScore"/>
      <tns:ScorerProperty Key="severityScorer" Value="SeverityScore"/>
      <tns:ScorerProperty Key="rarityScorer" Value="BestOfTwoScorer"/>
      <tns:ScorerProperty Key="countScorer" Value="LogNormalScore"/>
      <tns:DependsOn>LINUX01</tns:DependsOn>
      <tns:DependsOn>LINUX31</tns:DependsOn>
      <tns:DependsOn>LINUX21</tns:DependsOn>
      <tns:DependsOn>LINUX41</tns:DependsOn>
    </tns:ScoringSchema>
```	

## Complete default meta model 

The following default meta model calculates statistics that describes the message ids the occur within the time slice.  A summary of the 
information about the interval is provided in interval_nnn.xml.  The complete details about the
interval is provided in interval_nnn_debug.xml.   

```
    <tns:ScoringSchema id="LINUX61" ScoredEntity="message">
      <tns:ScorerClass>CriticalWordCountReporter</tns:ScorerClass>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX01" ScoredEntity="message">
      <tns:ScorerClass>ClusteringContextScore</tns:ScorerClass>
      <tns:ScorerProperty Key="numClustersSqrtNumMsgs" Value="true"/>
      <tns:ScorerProperty Key="numClustersSqrtNumMsgsFactor" Value="3"/>
      <tns:ScorerProperty Key="numRuns" Value="50"/>
      <tns:ScorerProperty Key="clusterContextFraction" Value="0.3"/>
      <tns:ScorerProperty Key="seed" Value="1"/>
      <tns:ScorerProperty Key="maxTrials" Value="100000"/>
      <tns:ScorerProperty Key="maxIdleTrials" Value="15000"/>
      <tns:ScorerProperty Key="minAppearThresh" Value="3"/>
      <tns:ScorerProperty Key="alpha" Value="0.1"/>
      <tns:ScorerProperty Key="minAverageInformationRatio" Value="2"/>
      <tns:ScorerProperty Key="allowEmptyClusters" Value="false"/>
      <tns:ScorerProperty Key="useTimelineForMutualInformation" Value="true"/>
      <tns:ScorerProperty Key="trace" Value="false"/>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX02" ScoredEntity="message">
      <tns:ScorerClass>FullBernoulliClusterAwareScore</tns:ScorerClass>
      <tns:ScorerProperty Key="ClusteringScorer" Value="ClusteringContextScore"/>
      <tns:ScorerProperty Key="FullProb" Value="true"/>
      <tns:DependsOn>LINUX01</tns:DependsOn>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX11" ScoredEntity="message">
      <tns:ScorerClass>LastSeenLoggingScorerContinuous</tns:ScorerClass>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX12" ScoredEntity="message">
      <tns:ScorerClass>LastSeenScorer</tns:ScorerClass>
      <tns:DependsOn>LINUX11</tns:DependsOn>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX21" ScoredEntity="message">
      <tns:ScorerClass>BestOfTwoScorer</tns:ScorerClass>
      <tns:ScorerProperty Key="firstScoreString" Value="FullBernoulliClusterAwareScore.logProb"/>
      <tns:ScorerProperty Key="secondScoreString" Value="LastSeenScorer.LogProbGivenLast"/>
      <tns:DependsOn>LINUX02</tns:DependsOn>
      <tns:DependsOn>LINUX12</tns:DependsOn>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX31" ScoredEntity="message">
      <tns:ScorerClass>SeverityScore</tns:ScorerClass>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX41" ScoredEntity="message">
      <tns:ScorerClass>LogNormalScore</tns:ScorerClass>
      <tns:ScorerProperty Key="baseScorer" Value="ClusteringContextScore"/>
      <tns:ScorerProperty Key="noPeneltyOnMean" Value="true"/>
    </tns:ScoringSchema>
    <tns:ScoringSchema id="LINUX51" ScoredEntity="message">
      <tns:ScorerClass>AdeWeightedMessageAnomalyScorerLogNormal</tns:ScorerClass>
      <tns:ScorerProperty Key="baseScorer" Value="ClusteringContextScore"/>
      <tns:ScorerProperty Key="severityScorer" Value="SeverityScore"/>
      <tns:ScorerProperty Key="rarityScorer" Value="BestOfTwoScorer"/>
      <tns:ScorerProperty Key="countScorer" Value="LogNormalScore"/>
      <tns:DependsOn>LINUX01</tns:DependsOn>
      <tns:DependsOn>LINUX31</tns:DependsOn>
      <tns:DependsOn>LINUX21</tns:DependsOn>
      <tns:DependsOn>LINUX41</tns:DependsOn>
    </tns:ScoringSchema>
```
