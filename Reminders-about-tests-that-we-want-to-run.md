## Tests required for first version of MiniDAQApp

* Configure the TriggerDecisionEmulator to generate TriggerDecisions that have request windows that are far off the actual time being processed by the Readout components and verify that the system gracefully reports that data is missing in the output to disk.  (Phil will do this.)

* requests in the future (Giovanna and/or Phil)

* Increase progressively number of links and check how many can be handled. First tests on `epdtdifogkv04` at CERN indicate that with 10 links, we're able to keep up with the full 2 MHz data rate (Done by Giovanna) :heavy_check_mark:

* With the maximum number of links that can be handled in input, progressively increase the trigger rate and try to reach the disc throughput limit.  To still be done

* Include a varied number of links into the trigger decision. (Done by Giovanna) :heavy_check_mark:

* Have variable readout windows for different trigger decision  (KAB)

* Make overlapping trigger requests and check that the readout code produces the correct output. We'll start this by just duplicating trigger decisions, so they're totally overlapping (but with the trigger number different)  (KAB)

* Check that Inhibits are generated when the disk rate can't support the data rate
   * As a simple test of this, I (Kurt) added a temporary 1.5 second sleep to the DataWriter code (this sleep happened every time a TriggerRecord was written).  With a 2-link system with a slowdown factor on 10, running on lxplus, I saw the expected initial rate of ~1.0 Hz for the first 10 events, and then inhibits started.  For the rest of the run, the overall rate was limited to ~0.67 Hz, as we would expect.  (Recall that the current threshold for generating an Inhibit is 5 TriggerRecords being processed by the Dataflow and Readout subsystems.)

## Tests to wait until after the first version of the MiniDAQApp

* Be able to send `stop` command and then `start` command to the same job. This will have to wait until we understand how to correctly stop and flush the queues

* Be able to send `scrap` command and then `conf` to the same job. The full sequence of commands would be `init -> conf -> start -> stop -> scrap -> conf -> start -> stop` so unfortunately this also depends on the stop/start test above