

The HOME LOCATION REGISTER HLR  is the reference database for subscriber data. The HLR has all the details like  customer ID, customer's Number, billing details and for prepaid plans with  INTELLIGENT NETWORK IN it has the details of the current charge of the prepaid account.

Various identification numbers and addresses are stored, as well as authentication parameters. This information is entered into the database by the network provider when a new subscriber is added to the system. The HLR in telecom database contains the master database of all the subscribers to a GSM PLMN.

The data it contains is remotely accessed by all the MOBILE SWITCHING CENTERS (MSCs) and the VISITOR LOCATION REGISTER. VLRs in the network and, although the network may contain more than one HLR, there is only one database record per subscriber – each HLR is therefore handling a portion of the total subscriber database.

The subscriber data may be accessed by either the IMSI or the MSISDN number. The data can also be accessed by an MSC or a VLR in a different PLMN, to allow inter-system and inter-country roaming.

The Basic Parameters stored in the HLR in telecom are listed below:

    Subscriber ID (IMSI and MSISDN)
    Current Subscriber VLR (Current Location)
    Supplementary Services Subscriber to (Caller Tone, Missed Call Alert, Any Other Services etc.)
    Subscriber Status (Registered or Deregistered)
    Authentication Key and AUC Functionality
    Mobile Subscriber Roaming Number

Visitor Location Register (VLR)

The VLR contains a copy of most of the data stored at the HLR. It is, however, temporary data which exists for only as long as the subscriber is “active” in the particular area covered by the VLR.

The VLR database will therefore contain some duplicate data as well as more precise data relevant to the subscriber remaining within the VLR coverage (here coverage means status of customer of last lac location area code updation )

The VLR provides a local database for the subscribers wherever they are physically located within a PLMN, this may or may not be the “home” system. This function eliminates the need for excessive and time-consuming references to the “home” HLR database.

The additional data stored in the VLR in telecom is listed below:

    Location Area Identity (LAI).
    Temporary Mobile Subscriber Identity (TMSI).
    Mobile Station Roaming Number (MSRN).
    Mobile status (busy/free/no answer etc.).

Location Area Identity in Both VLR and HLR in TELECOM

Cells within the Public Land Mobile Network (PLMN) are grouped together into geographical areas. Each area is assigned a Location Area Identity (LAI), a location area may typically contain 30 cells.

Each VLR controls several LAIs and as a subscriber moves from one LAI to another, the LAI is updated in the VLR. As the subscriber moves from one VLR to another, the VLR address is updated at the HLR.

Temporary Mobile Subscriber Identity (TMSI) is in VLR

The VLR controls the allocation of new Temporary Mobile Subscriber Identity (TMSI) numbers and notifies them to the HLR. The TMSI will be updated frequently, this makes it very difficult for the call to be traced and therefore provides a high degree of security for the subscriber.

The TMSI may be updated in any of the following situations:

    Call setup.
    On entry to a new LAI.
    On entry to a new VLR.

Mobile Subscriber Roaming Number

As a subscriber may wish to operate outside its “home” system at some time, the VLR can also allocate a Mobile Station Roaming Number (MSRN). This number is assigned from a list of numbers held at the VLR (MSC). The MSRN is then used to route the call to the MSC which controls the base station in the MSs Current location.

The database in the VLR can be accessed by the IMSI, the TMSI or the MSRN. Typically there will be one VLR per MSC. thats true behind vlr and hlr in telecom

Before discussing the SS7 module, there are some terminologies that must be known;
Terminology

GLOBAL TITLE (GT): Each node in the core of the operator (MSC,VLR,..etc) has its own address (i.e public IP) in the format of an international number ,example: +441234567890. This is the address used for routing traffic to and from  the nodes and in between the MOBILE NETWORK OPERATORS (MNO)

VISITOR LOCATION REGISTER (VLR)

POINT CODE (PC): Communication in SS7 network is done on a hop by hop basis in order to reach the final destination (GT). The PC is a 4-5 digits code that determines the next peer hop that the packets should go through (STP SIGNAL TRANSFER POINT) in order to reach their destination. When you get an SS7 access your SS7 provider is your peer, and the peer PC should be set to their (POINT CODE).

INTERNATIONAL MOBILE SUBSCRIBER IDENTITY (IMSI): Is the most important target parameter. It is the subscriber ID that is used in all operations within the home operator or for roaming operations between operators. This is the first subscriber info that should be gathered as all critical and important attacks (i.e interception, fraud) is done with the IMSI.

Mobile Station International Subscriber Directory Number (MSISDN): The phone number

International Mobile Equipment Identity (IMEI): is a unique number for each mobile device. The IMEI number is used by a GSM network to identify valid devices and therefore can be used for stopping a stolen phone from accessing that network. For example, if a mobile phone is stolen, the owner can call their network provider and instruct them to blacklist the phone using its IMEI number.The importance of this info is that some extension of IMEI (IMEISV) provides the software version as well of the handset, allowing to initiated a more targeted client side attack

