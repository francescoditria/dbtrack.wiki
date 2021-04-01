The program textual output is list of Individual, General and Double Trackers found in the database.<br>
For each traker, both the _vulnerability_ and the _security_ range is reported.<br>
A range is a numeric interval [_k_, _h_], where _k_ is the lower bound and _h_ is the upper bound.<br>
Given a range [_k_, _h_], an aggregate query _Q_ having a logical expression _L_ is rejected if COUNT(_L_) < _k_ or COUNT(_L_) > _h_.<br>
The _vulnerablity_ range is the interval where the tracker works.<br>
The _security_ range is the interval where the tracker is neutralized.<br>