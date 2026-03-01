Hayden Carlson
Submitted 3/31/2024
Coded in Python. Exectuable file name is mainGBN.py

To run this code, execute the command py mainGBN.py.
Modify instance variables in simulator.py to change packet loss
probability or corruption probability.

This program simulates a client-server model using the Go-Back-N protocol.
The sender recieves data from the application layer. If the circular buffer
is not full, it wraps the data in a packet and adds it to its queue.
To send this data, we start a timer and send every packet in the circular buffer
that hasn't been acknowledged. The receiver sends back an ACK for every 
non-duplicate packet it receives. The sender receives this ACK, and assumes
all packets with a lower ACK have also been received. The sender then removes
the ACKed packets from the circular buffer. If the receiver doesn't get an ACK
back for the last item in it's buffer, the timer will time out and we will retransmit
all of the unACKed packets.

S_output() receives a packet from the application layer. If the buffer is not full,
it wraps this data in a packet, adds it to the buffer, sends it to layer three, and 
increments the sequence number. If the buffer is full, it drops the data

S_input() first checks that the ACK is not corrupted using a checksum.
If it is, it drops the packet. Otherwise it makes sure the ACK is between
the base and the sequence number, which represent the start and end of the
buffer indexes that our unACKed packets exist, respectively. If the ACK is
out of place, it drops it. Otherwise it updates its base to the received ACK
plus one and pops the corresponding packet from the queue. If we have received
a cumulative ACK for all the packets, we remove the timer. Otherwise we restart the timer.

S_handle_timer() retransmits all packets in the queue, whether they have been
ACKed or not.

R_input() drops the received packet if the checksum indicates that the
data has been corrupted, as well as sends a duplicate ACK. Otherwise
it sends this packet to the application layer and sends
an ACK to the sender. It then increments the sequence number to
make sure it aligns with that of the sender.

Test Cases:

○ 1) nsimmax = 30, lossprob = 0, corruptprob = 0, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  60
 Total Number of Retransmissions               ->  0
   Total Number of Retransmitted Data Packets  ->  0
   Total Number of Retransmitted ACKs          ->  0
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  0
   Total Number of Corrupted Data Packets      ->  0
   Total Number of Corrupted ACKs              ->  0
 Final Simulation Time                         ->  30013.71643205746
===========STATISTICS==========

There are no messages lost or corrupted, so there is never a need to retransmit data.
The 60 messages sent are made up of 30 data packets and thirty ACKs.
The high lambda time as well as the reliable data transfer ensure that the buffer
will never be full, so there is no dropped data packets. The simulation time is only
high because the lambda time is acting as a bottleneck.
The statistics are very similar for GBN and SNW in this case.

○ 2) nsimmax = 30, lossprob = 0, corruptprob = 0, Lambda = 100

===========STATISTICS==========
 Total Number of Messages Sent                 ->  60
 Total Number of Retransmissions               ->  0
   Total Number of Retransmitted Data Packets  ->  0
   Total Number of Retransmitted ACKs          ->  0
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  0
   Total Number of Corrupted Data Packets      ->  0
   Total Number of Corrupted ACKs              ->  0
 Final Simulation Time                         ->  3007.817770780494
===========STATISTICS==========

The statistics are identical to case 1, other than the final simulation time.
One might expect the lower lambda time to cause packets to be dropped. 
But since there is no need for retransmission, the buffer is able to get rid of 
packets at a rate high enough to ensure that it does not become full. The 
simulation time is about one tenth that of test 1 because the lambda is one
tenth of the lambda in case 1, and it is still acting as a bottleneck.
The statistics are very similar for GBN and SNW in this case.

○ 3) nsimmax = 30, lossprob = 0.2, corruptprob = 0, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  86
 Total Number of Retransmissions               ->  26
   Total Number of Retransmitted Data Packets  ->  17
   Total Number of Retransmitted ACKs          ->  9
 Total Number of Dropped Packets               ->  9
   Total Number of Dropped Data Packets        ->  9
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  0
   Total Number of Corrupted Data Packets      ->  0
   Total Number of Corrupted ACKs              ->  0
 Final Simulation Time                         ->  30042.188367997718
===========STATISTICS==========


Now that the loss probability is 0.2, about one third of the traffic
are retransmissions. There are about twice as many retransmitted data
packets as ACKs, because if a data packet is lost, the receiver will never
see it so it will not retransmit. On the other hand, if an ACK is lost, both
the data packet and ACK must be retransmitted. It makes sense that the number
of retransmitted ACKs is equal to the number of dropped ACKs, because duplicate
ACKs are dropped. It also makes sense that the receiver and sender had about the
same number of dropped ACKs and data packets. The lambda time is still acting as
a bottleneck, which is why the simulation time is similar to that of case 1.
The statistics are very similar for GBN and SNW in this case.

○ 4) nsimmax = 30, lossprob = 0, corruptprob = 0.3, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  94
 Total Number of Retransmissions               ->  34
   Total Number of Retransmitted Data Packets  ->  17
   Total Number of Retransmitted ACKs          ->  17
 Total Number of Dropped Packets               ->  34
   Total Number of Dropped Data Packets        ->  17
   Total Number of Dropped ACKs                ->  17
 Total Number of Corrupted Packets             ->  24
   Total Number of Corrupted Data Packets      ->  11
   Total Number of Corrupted ACKs              ->  13
 Final Simulation Time                         ->  30067.36304163936
===========STATISTICS==========

It makes sense that there are slightly more messages sent in this case than in case 3.
This is because retransmission is required whether the data was corrupted or lost,
and the probability in this case of a message not being sent properly is slightly higher
than it was in case 3. About a third of our messages sent are retransmissions, and it 
was just as likely for an ACK to be corrupted as a data packet. We still drop packets and ACKs
when they are corrupted, so it makes sense that these statistics are comprable. One might
assume that the number of corrupted packets should equal the number of retransmissions.
This is not true since a corrupted packet may only have the sequence number or ACK number 
corrupted, in which case it will be counted as a duplicate packet or ACK, even though it is not.
The lambda in this case is still the bottleneck. Since there were 94 messages sent and 34 retransmissions,
we know there were 60 successful messages sent, so nothing was  dropped. The statistics
are very similar for GBN and SNW in this case.

○ 5) nsimmax = 30, lossprob = 0.2, corruptprob = 0.3, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  177
 Total Number of Retransmissions               ->  117
   Total Number of Retransmitted Data Packets  ->  70
   Total Number of Retransmitted ACKs          ->  47
 Total Number of Dropped Packets               ->  76
   Total Number of Dropped Data Packets        ->  47
   Total Number of Dropped ACKs                ->  29
 Total Number of Corrupted Packets             ->  43
   Total Number of Corrupted Data Packets      ->  25
   Total Number of Corrupted ACKs              ->  18
 Final Simulation Time                         ->  30215.218173788016
===========STATISTICS==========

The fact that there are 117 retransmissions and 177 messages sent means that there were 60 successful
messages sent. This means all data was eventually sent and received, since we wanted to send 30 data packets.
The number of corrupt data packets plus the number of dropped data packets is greater than the number
of retransmitted data packets. This is because a packet can be both corrupted and dropped. If the packet is
corrupted, we cannot know if the ACK was a duplicate, since the ACK itself may be corrupted. This is why 
the number of corrupt packets is higher one might expect in comparison to the number of duplicates.
The lambda time is still acting as a bottleneck, which is why the simulation time is similar to that of case 4.
We have more retransmissions of ACK in GBN because the timer is used cumulatively rather
than individually, as is done in SNW.

○ 6) nsimmax = 30, lossprob = 0.8, corruptprob = 0.8, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  3210
 Total Number of Retransmissions               ->  3150
   Total Number of Retransmitted Data Packets  ->  2627
   Total Number of Retransmitted ACKs          ->  523
 Total Number of Dropped Packets               ->  620
   Total Number of Dropped Data Packets        ->  523
   Total Number of Dropped ACKs                ->  97
 Total Number of Corrupted Packets             ->  523
   Total Number of Corrupted Data Packets      ->  438
   Total Number of Corrupted ACKs              ->  85
 Final Simulation Time                         ->  30395.922773384038
===========STATISTICS==========

The high loss probability and corruption probability have increase the number
of retransmissions by a lot. The fact that there are 60 more total messages sent
than restransmissions shows that all packets were succesfully sent and received. Most of
the lost messages are due to retransmitted data packets, which makes sense because
an ACK will only be sent when a data packet is received, and the probablity of it being received
is only 0.2. This is why we have far ferwer corrupted ACKs and dropped ACKs than packets.
The high lambda time is still acting as a bottleneck, so the high retranmissions are not
affecting the final simulation time. In SNW, the high loss and corruption paired with a lower
lambda time caused us to not be able to transmit every packet. In GBN, however, we sent every 
message succesfully.

○ 7) nsimmax = 30, lossprob = 0.8, corruptprob = 0.8, Lambda = 100000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  5250
 Total Number of Retransmissions               ->  5190
   Total Number of Retransmitted Data Packets  ->  4352
   Total Number of Retransmitted ACKs          ->  838
 Total Number of Dropped Packets               ->  984
   Total Number of Dropped Data Packets        ->  838
   Total Number of Dropped ACKs                ->  146
 Total Number of Corrupted Packets             ->  833
   Total Number of Corrupted Data Packets      ->  693
   Total Number of Corrupted ACKs              ->  140
 Final Simulation Time                         ->  3004663.8200708027
===========STATISTICS==========

The fact that there are 60 more total messages sent than restransmissions shows
that all packets were succesfully sent and received. The statistics are all the same
as case 6 except for the simulation time. This is because the lambda is ten times higher,
and since it is a bottlneck, it makes sense that the simulation will take ten times longer.
We have fewer dropped ACKs in GBN than SNW because a dropped ACK is not detected if another ACK
is sent with a higher ACK number, since GBN uses cumulative ACKs.

