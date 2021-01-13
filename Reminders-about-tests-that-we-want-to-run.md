* Configure the TriggerDecisionEmulator to generate TriggerDecisions that have request windows that are far off the actual time being processed by the Readout components and verify that the system gracefully reports that data is missing in the output to disk.

* Increase progressively number of links and check how many can be handled. First tests on epdtdifogkv04 indicate that with more than 2 links we can't keep up with 2 MHZ fake input rate. :exclamation:

* stop/start

* It seems that most modules have not implemented a scrap command, thus scrap/conf is not possible yet. :unamused:

* With the maximum number of links that can be handled in input, progressively increase the trigger rate and try to reach the disc throughput limit.

* Include a varied number of links into the trigger decision. :heavy_check_mark:

* Have variable readout windows for different trigger decision.

* overlapping trigger requests

* measure triggers being written at disk rate

* test that Inhibits are generated when the disk rate can't support the data rate