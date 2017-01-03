# In Flight Work
## Glens Falls 1.1.0  target 1Q 2017

Provide improved lifecycle support for ADE by

* creating a new bash script (java class) to remove periods(days) from the training set that are unusual 
* updating existing  ADE commands  to support duration
   * Train
    * Verify
* creating new bash script which can be invoked by a work scheduler like cron to keep the model used to 
evaulate (Analyze) the current message traffic using the new duration parameter of Train and Verify up to
date.
