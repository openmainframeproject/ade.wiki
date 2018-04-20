# Anomaly Detection Engine for Linux Logs (ADE)

ADE can process a large numbers of logs from a large number of Linux systems to
create a compact summary of those logs. The summary identifies and
consolidates similar text strings into a single message and assigns it
a key (message id). &nbsp;The summary determines if &nbsp;the
message id are being issued when expected, are being issued at the expected
rate during a time slice, and how often during the day are the message
or a similar message (same message id) issued.<br>

You can use those results to examine

- A set of logs to find anomalies which may be
helpful when attempting to find
the root cause of a problem or incident
- The currently generated logs to find anomalies which may be
helpful when attempting to find the cause of an on-going problem or incident

More details about ADE are available in Github pages<a href="http://openmainframeproject.github.io/ade/" target="_blank"> http://openmainframeproject.github.io/ade/ </a>.

## Core Infrastructure Initiative Self Assessment

- [Core Infrastructure Self Assessment](https://github.com/openmainframeproject/ade/wiki/Self_Assesment_CII)

## Frequently Asked Questions

- [Where information extracted by ADE is stored](https://github.com/openmainframeproject/ade/wiki/Where-ADE-stores-information)
- [How ADE organize information for analysis](https://github.com/openmainframeproject/ade/wiki/How-does-ADE-organize-information)
- [How does ADE find unusual messages within an interval](https://github.com/openmainframeproject/ade/wiki/How-does-ADE-find-unusual-messages-within-an-interval)
- [How does ADE find unusual intervals](https://github.com/openmainframeproject/ade/wiki/How-does-ADE-find-unusual-intervals)
- Why does ADE use a one hour interval length, but provide ten minute time slices ![underconstuction](https://github.com/openmainframeproject/ade/wiki/images/Enobres.png)

## Hints and Tips

- [Examples of how to update style sheets to improve the visualization of ADE output](https://github.com/openmainframeproject/ade/wiki/Hints-on-how-to-update-XSLT)
- [Examining ADE data using R to understand the behavior of your systems](https://github.com/openmainframeproject/ade/wiki/Examine-ADE-output-using-R)
- [How to make a contribution to ADE](https://github.com/openmainframeproject/ade/wiki/How-to-contribute-to-ADE)
- How to look at information stored in JDBC compliant database ![underconstuction](https://github.com/openmainframeproject/ade/wiki/images/Enobres.png)

## Other resources

- [Presentation by James Caffrey at Marist ECC 2016 conference](https://github.com/openmainframeproject/ade/wiki/ADE%20-%20finding%20the%20unusual%20in%20logs.ppt)

_Made contain links to external web pages that are not maintained by ADE_
