Hayden Carlson
Submitted 3/13/2024
Coded in Python. Exectuable file name is mainSNW.py

To run this code, execute the command py mainSNW.py.
Modify instance variables in simulator.py to change packet loss
probability or corruption probability.

This program simulates a client-server model using the stop and wait protocol.
The client receives a data packet from the application layer, sends it to
the server, and waits for a response from the server. If it does not receive a 
response, it times out and resends the request. If the response is corrupted or
a duplicate response from a previous request, it resends the response. The server 
passes this packet to its applicztion layer and sends back an aknowledgement response.
The client and server have a binary sequence number and ack number, respectively, that
they use to identify duplicate packets.

S_output() makes sure that it is not waiting for a packet. If it isn't, it creates a new packet
with data from the application layer, sends that packet to layer 3, starts a timer, and
changes its state to indicate that it is waiting for an acknowldgement, and iterates the total number
of messages sent. If it is, it just drops the message from layer 1 and increments the
droppedData and droppedTotal statistics.

S_input() checks if it is expecting an acknowldgement, the acknowledgment has the ack number we are
expecting, and the ack is uncorrupted. If this is true, it removes the timer, updates it's state to
be waiting for a layer 5 message, and inverts its sequence number. If any of these were false it updates the droppedAck
and droppedTotal statistics. If the checksum was incorrect it also updates the corruptedData and corruptedTotal statistics.
If the ack number was unexpected it updates the corruptedAck and corruptedTotal statistics.

S_handle_timer() makes sure that it is waiting for an ack. If it is, it resends the packet to layer three,
restarts the timer, and increments the retransmittedData and retransmittedTotal statistics.

R_input() checks that the packet is is receiving is uncorrupted and has the expected sequence number.
If these are true, it sends the message in the packet to the application layer, sends and ack to the client, and 
inverts it's sequence number. If this is false it sends an inverted ack and increments the retransmittedAck and
retransmittedTotal statistics. If it was corrupted then it also increments the corruptedData and corruptedTotal statistics.

An instance variable called current_packet was added, so that the sender could keep track of the current packet. This will
make it quick for the sender to retransmit the packet and make it unnecessary for the sender to re-ask for the packet from layer 5.

Test cases:

1) nsimmax = 30, lossprob = 0, corruptprob = 0, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  30
 Total Number of Retransmissions               ->  0
   Total Number of Retransmitted Data Packets  ->  0
   Total Number of Retransmitted ACKs          ->  0
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  0
   Total Number of Corrupted Data Packets      ->  0
   Total Number of Corrupted ACKs              ->  0
 Final Simulation Time                         ->  30010.668539247054
===========STATISTICS==========

There are no data packets or acks that are corrupted or lost, so there is no need to retransmit data.
The high lambda time and the fact that we don't have retransmissions is responsible for the fact that
there were no dropped packets. Since we didn't lose any packets, we never timed out, so ther is no way
for us to have any dropped ACKs. The simulation time is high because the lambda is high, meaning
that there are long periods between the sender receiving data from layer 5.


2) nsimmax = 30, lossprob = 0, corruptprob = 0, Lambda = 100

===========STATISTICS==========
 Total Number of Messages Sent                 ->  30
 Total Number of Retransmissions               ->  0
   Total Number of Retransmitted Data Packets  ->  0
   Total Number of Retransmitted ACKs          ->  0
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  0
   Total Number of Corrupted Data Packets      ->  0
   Total Number of Corrupted ACKs              ->  0
 Final Simulation Time                         ->  3009.77897662203
===========STATISTICS==========

Most output is the same as before. There is more likely to be a dropped data packet than the last test
since the lambda is lower. However, the fact that we don't require retransmissions allows for
the stop and wait protocol to be fast enough to still keep up with this lower lambda. Our lambda is a 
tenth of the last test case, so it makes sense that our simulation ran about ten times faster.


3) nsimmax = 30, lossprob = 0.2, corruptprob = 0, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  30
 Total Number of Retransmissions               ->  34
   Total Number of Retransmitted Data Packets  ->  22
   Total Number of Retransmitted ACKs          ->  12
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  0
   Total Number of Corrupted Data Packets      ->  0
   Total Number of Corrupted ACKs              ->  0
 Final Simulation Time                         ->  30037.547081682686
===========STATISTICS==========

The lambda is still high enough in comparison to the lower rate of retransmission that it makes
sense that we don't drop any packets or ACKs. Since the corrupt probability is 0, it makes sense
that no packets were corrupted. There are about twice as many retransmitted data packets as there are ACKs.
This is because ACKs will only be retransmitted when a packet is successfully sent to the receiver, and
then the ACK is lost. On the other hand data packets will be retransmitted when an ACK was lost or
when the prior data packet is lost. This test took about the same amount of time as the last because
the lambda is acting as a bottleneck.


4) nsimmax = 30, lossprob = 0, corruptprob = 0.3, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  30
 Total Number of Retransmissions               ->  48
   Total Number of Retransmitted Data Packets  ->  24
   Total Number of Retransmitted ACKs          ->  24
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  41
   Total Number of Corrupted Data Packets      ->  31
   Total Number of Corrupted ACKs              ->  10
 Final Simulation Time                         ->  30008.591012693112
===========STATISTICS==========

No packets were dropped because of the high lamdba and the low need for retransmissions.
This test has slightly more retransmissions than the last test. This makes sense because a 
corrupted ACK or data packet and a lost ACK or data packet all require retransmissions. Since
the loss probability is 0, it makes sense that we didn't lose any packets. The number of total
corrupted packets is slightly more than the number of lost packets in the last test, which makes
sense since the probability is 0.3 here rather than 0.2. The lambda still seems to be acting as
a bottleneck, so the simulation time is similar to that if we had no corrupted packets.


5) nsimmax = 30, lossprob = 0.2, corruptprob = 0.3, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  30
 Total Number of Retransmissions               ->  72
   Total Number of Retransmitted Data Packets  ->  43
   Total Number of Retransmitted ACKs          ->  29
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  36
   Total Number of Corrupted Data Packets      ->  29
   Total Number of Corrupted ACKs              ->  7
 Final Simulation Time                         ->  30037.05953097541
===========STATISTICS==========

The high lambda is still preventing data packets and ACKs from being dropped.
We should have about the number of retransmissions here as the combined amount
of tests 3 and 4, since this is combining their corruption prbability and loss probability.
This checks out, since tests 3 and 4 combine to 70 retransmissions, and we had 72 retransmssions.
About half of our retransmssions were do due corrupted packets, which makes sense since the loss
probability and corruption probability are close to the same. The lambda still seems to be acting as
a bottleneck, so the simulation time is similar to that if we had no corrupted or lost packets.


6) nsimmax = 30, lossprob = 0.8, corruptprob = 0.8, Lambda = 1000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  9
 Total Number of Retransmissions               ->  1128
   Total Number of Retransmitted Data Packets  ->  949
   Total Number of Retransmitted ACKs          ->  179
 Total Number of Dropped Packets               ->  21
   Total Number of Dropped Data Packets        ->  21
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  205
   Total Number of Corrupted Data Packets      ->  192
   Total Number of Corrupted ACKs              ->  13
 Final Simulation Time                         ->  33335.65364296825
===========STATISTICS==========

Our number of messages sent has gone down dramatically. This is because our lambda is no
longer long enough to give enough time for us to achieve a round-time trip. There is only a 
four percent chance of having no retransmissions for a given message. Our retransmissions are very high,
with most of the retransmissions occuring due to a lost packet. This is because if the sender does not receive
a packet because it was lost, it update the number of packets lost, but does not update the number of corrupt packets,
even though the lost packedt may have also been corrupted. So there were more corrupt packets than the statistics tell us,
but there is no way to count them all. there were very few corrupt ACKs compared to other problems because most of the time,
we didn't even make it far enough for the sender to receive an ACK and check if it was corrupted. In that 
process it was very likely that the data packet or ACK was lost, in which case the receiver has nio way of checking if 
the ACK was corrupted. These retransmissions are causing the final simulation time to increase, specifically the last 
packet, since many of the other packets were dropped so they didn't affect the simulation time.


7) nsimmax = 30, lossprob = 0.8, corruptprob = 0.8, Lambda = 100000

===========STATISTICS==========
 Total Number of Messages Sent                 ->  30
 Total Number of Retransmissions               ->  6007
   Total Number of Retransmitted Data Packets  ->  5029
   Total Number of Retransmitted ACKs          ->  978
 Total Number of Dropped Packets               ->  0
   Total Number of Dropped Data Packets        ->  0
   Total Number of Dropped ACKs                ->  0
 Total Number of Corrupted Packets             ->  1005
   Total Number of Corrupted Data Packets      ->  977
   Total Number of Corrupted ACKs              ->  28
 Final Simulation Time                         ->  3002202.435801209
===========STATISTICS==========

We were able to send every packet without any drops. This is because the lambda time is 
so high that it provided enough time for the the sender to successfully send a data packet 
and receive and ACK, even though it required a ton of retransmissions. Most of our Retransmissions
come from a lost packet, because that is the first step, and a packet that was lost and corrupted
cannot be verified as corrupted since it was never received. Our number of corrupted ACKs is low
for the same reason explained in test number six. Our time is about ten times higher than the
last case, since our lambda is ten times as high. However, yoiu can see that both tests for
time contain a similar number in the thousands place. This is the amount of time taken for the last message to
be successfully sent and acknowledged. Since the loss probability and corruption probability is the
same in this test as the last, it makes sense that a successful message and ACK, when not constrained
by the lambda, would take the same amount of time in both cases.