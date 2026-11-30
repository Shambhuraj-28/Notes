# Sending Over 8 bytes

* a CAN Frame can only carry 8 bytes in a single frame. hence a transport layer protocol named SAE J1939-21 is used to specify how the transmission of message more that 8 bytes occurs.

* The Transport Layer protocol uses following types of Frames to facilitate the data transmission
  * TPCM - Transport Protocol Connection Management: the two nodes talk with each other and decide whether to transmit the data frames or not.
  * TPDT - Transport Protocol Data Transfer: the frame that transmits data
  * BAM - Broadcast Announcement Message: the frame that announces to all nodes that data is being transmitted.

* Steps for Peer to Peer Data Transmission:
  1. Transmitting node Sends RTS (request to send) when it is ready
  2. Recipient node sends CTS (Clear to send) when it is ready
  3. multiple TPDT frames are sent that carry the actual payload
  4. After completing transmission the frame sends EoM_ACK (End of Message Acknowledgement)

* Steps for Broadcasting
  1. Transmitting node sends BAM (Broadcast Announcement Message).
  2. The data bits are transmitted using TPDT.

* ConnAbort Message: it is a TPCM Message that either transmitting node or recipient node sends to terminate the connection session right there. whether before data bytes are transmitted or during.

# Questions
  * How the recipient frame knows how much data is coming?
    * This job is done by RTS Frame itself
    * The first byte carries 16, that tells the recipient node that transmitting node requests data
    * The rest of the bytes represent the information such as total message size, total TPDT Packets and PGN of the payload data.

  * Why does the TCPM.RTS Message carry the PGN of payload data?
    * Because TCPM, TPDT Frames have their own PGN inside their 29 bit identifiers.

  * Is Transport protocol SAE J1939-21 Used in case of payload less than 8 bytes?
    * No it is not used. A single CAN Frame is directly used.

# Reference
(https://wellstsai.com/en/post/j1939-introduction/#how-is-data-defined-and-decoded)