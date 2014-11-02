Here is a list of ideas that should be changed in Csound 7

* Remove initonly flag (to process with init pass only). Remove csound->initonly and its uses.
* Remove API function csoundYield(csound), as well as the CsoundYieldCallback and Callback setter. The API members: csound->evt_poll_cnt and csound->evt_poll_maxcnt are no longer needed.
