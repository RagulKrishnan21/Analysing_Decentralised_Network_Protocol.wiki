**Welcome to the Analysing_Decentralised_Network_Protocol wiki!**

1. Download the BitTorrent software from the given link https://www.bittorrent.com/

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/8aca58f8-8ecf-45d2-a953-14e33f2a5d3a)

Then open your torrent file and start the download at least 20%. Stop the capture and document the answers tothe following questions:

Give a detailed study about the working of BitTorrent in your downloading scenario.

**Working of BitTorrent:**

1. A computer joins a BitTorrent network by loading a torrent file into the BitTorrent client.

2. BitTorrent network contacts a tracker specified in the torrent file. This tracker contains a special server keeping a track of all connected computers.

3. The BitTorrent client then downloads the bits of files in the torrent.

4. The BitTorrent clients then upload that data to other BitTorrent.

5. This creates a huge swarm of BitTorrent downloading and uploading the same torrent.

***

**Protocol Level Analysis:**

BitTorrent peer-to-peer (P2P) protocol finds users with files other users want and then downloads pieces of the files from those users simultaneously. Consequently, transmission rates are faster than with http and ftp, which both download files sequentially from only one source.

***

**Tracker’s status:**

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/35bc3af9-f212-49cc-82bc-b8885bb8bc54)

The "tracker" of a P2P system is used to lookup which peers hold (or partially hold) a given object. There are various designs for the tracker function, from a single-server tracker, to multiple-server tracker system, to DHT-based serverless systems.

***


**DHT status:**

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/837efc7e-9f0b-499f-b02e-711c28f9942d)


The Distributed Hash Table (DHT) network is a feature in uTorrent that allows us to download torrents from other users who have not shared their torrent file. By enabling DHT, we can improve the stability of the torrent downloads and increase the number of sources for our file.

***

**Identify other peers involved in the communication:**

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/0d1a9207-c8a3-42e7-a4f2-f1191d671098)


***

**Try to identify the name of the file downloaded.**

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/0e236ac7-f0a3-4a42-80b0-da5e267843b1)

In the filter, we can filter out 200-OK responses and see the data of the website.

We can also see metadata of the file being transferred in the form of hash in the UDP filter

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/a9b17fea-7682-4546-885b-6af952fc1b49)


***

**Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.**

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/b052e1e8-a1de-4d95-ac30-91185c67ca81)

(i) After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic.

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/7fc17a6a-9d30-4db0-b837-3dc6ed077c07)

![image](https://github.com/RagulKrishnan21/Analysing_Decentralised_Network_Protocol/assets/140303514/e0027325-87c5-4fae-ba56-7292439ac4d9)

Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent.

