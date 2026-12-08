# Distributed Computing (IE354) — Chapter-wise exam checklist

**Exam: 10 December 2026**  
**First coding practice:** Iterative UDP Echo server → iterative TCP Max server → Java multicast sender/listener → Java RMI.

The three units below follow the syllabus image. The chapter numbers 1–6 follow the course’s introductory and socket material. Unit III is organized by the names on the syllabus. Coulouris and Peterson/Davie use their own chapter numbers. Page references below count from page 1 of each PDF. The priorities are based on the syllabus, course presentation and three minor papers. The minor papers show the kinds of answers previously required.

## Which chapters have coding?

| Chapter or topic | What to prepare |
| --- | --- |
| 1. Introduction, networks and OS | Mostly explanation and diagrams. Know `Thread`, `Runnable`, `start()`, races and `synchronized` for concurrent servers. |
| 2. Interprocess communication | Diagrams plus short serialization code. Know `Serializable`, object streams and what Protobuf buys you. |
| 3. Distributed computing paradigms | Architecture diagrams and comparisons. Apply them to concrete examples. |
| 4. Socket API | **Core Java.** UDP send/receive, TCP client/listener, stream handling, timeout and basic JSSE API recognition. |
| 5. Client–server | **Core Java.** Daytime and Echo, iterative UDP Echo, iterative TCP Max, threaded server skeleton, state placement. |
| 6. Group communication | **Core Java.** Multicast sender/listener and whiteboard code reading. FIFO, causal and total ordering are trace exercises. |
| Unit III. Distributed objects / RPC / RMI | **Java.** Remote interface, implementation/export, registry binding/lookup, client, serializable compute tasks. |
| Unit III. P2P / Chord | **Pseudocode and calculations.** Hash ring, finger table, lookup and stabilization. |
| Unit III. Distributed algorithms | **Pseudocode and execution traces.** Paxos, ordered multicast, gossip, MapReduce. Also review election and mutual exclusion handouts. |

## Unit I — Foundations

### Chapter 1 — Introduction, networks and OS

- [ ] Define a distributed system and explain concurrency, lack of a global clock and independent failures. Give examples and contrast centralized and distributed designs.
- [ ] Explain resource sharing, heterogeneity, middleware, openness, security, scalability, failure handling, concurrency, transparency and quality of service. Give examples of access, location and failure transparency for the old paper.
- [ ] Draw a Web request through client, DNS and server. Explain HTTP request/response, URI vs URL, Web resources, basic caching and the distinction between Web and network infrastructure.
- [ ] Compare OSI and TCP/IP layers. Explain application protocols, TCP vs UDP, IP addressing, IPv4 vs IPv6, endpoint addresses, logical ports, well-known versus ephemeral ports, and encapsulation.
- [ ] Draw a DNS lookup using stub, recursive resolver, root, TLD and authoritative server. Explain delegation, caching/TTL, common record types, replication and why hierarchical administration helps scalability and fault tolerance.
- [ ] Explain process state transitions, process vs thread, concurrency vs parallelism, and thread safety. Trace a race and show `Thread`/ `Runnable` and a synchronized shared operation.

### Chapter 2 — Interprocess communication

- [ ] Draw the IPC model with two processes and endpoints. Describe connect, send, receive and disconnect. Contrast connection-oriented and connectionless communication and unicast vs multicast.
- [ ] Trace the four combinations of synchronous/asynchronous send and receive. Explain blocking, background threads, polling/callbacks, readiness, timeouts and deadlock. Be ready for async send plus async receive and disadvantages of async receive.
- [ ] Draw both an event diagram and a sequence diagram for request/reply or an HTTP session. Label sends, receives and causal order.
- [ ] Define marshalling, flattening, encoding, serialization and unmarshalling. Explain byte order, character encodings, object graphs and representations across different languages and architectures.
- [ ] Write a minimal `Serializable` class and object-stream round trip. Explain `serialVersionUID`, `transient`, static fields, class availability/versioning, reference sharing and `Externalizable`. Recognize XML serialization.
- [ ] Compare Java native serialization, XML/JSON and Protobuf. Explain schema, numbered fields, compact binary encoding, varints/ZigZag, compatibility and code generation. Recognize Avro, FlatBuffers and Apache Arrow as extensions where covered by the data-motion deck.

### Chapter 3 — Distributed computing paradigms

- [ ] Draw message passing, client–server and P2P. Explain which participants initiate services and where control/state reside.
- [ ] Compare message-oriented middleware, queues and publish/subscribe. Explain spatial decoupling (sender need not know the destination process) and temporal decoupling (the parties can operate at different times when delivery is buffered/persistent).
- [ ] Compare RPC and distributed objects/RMI. Label the interfaces, proxies, parameter marshalling and remote failure path.
- [ ] Explain object spaces/tuple spaces, mobile agents, network services, groupware and service-oriented architecture. Prepare an example and a design trade-off for each.
- [ ] Review the evolution material on Web services, SOAP/REST and modern asynchronous service designs. Compare coupling, scalability and where bottlenecks form.

## Unit II — Java network programming

### Chapter 4 — The Socket API

- [ ] Draw connectionless datagram flow and connection-oriented stream flow. Explain why UDP preserves datagram boundaries and TCP applications must agree on framing.
- [ ] Write UDP sender and receiver using `InetAddress`, `DatagramSocket`, `DatagramPacket`, `send()` and `receive()`. Bind the server to its service port and let a typical sending client use an ephemeral port.
- [ ] Extract data using packet offset and length. Use the received source address/port for a response. Explain buffer truncation, timeout with `setSoTimeout()` and why UDP `connect()` sets a peer without a handshake.
- [ ] Write a TCP client and server using `Socket`, `ServerSocket`, `accept()`, input/output streams, flushing and resource cleanup. Explain backlog, the accepted socket vs the listening socket, and the conceptual socket → bind → listen → accept / connect mapping.
- [ ] Sketch a socket-based middleware wrapper for send/receive. Compare ordinary sockets with `SSLSocket` and `SSLServerSocket`. Know what TLS adds and the role of factories and certificates.

### Chapter 5 — The client–server paradigm

- [ ] Trace the Daytime protocol and Echo protocol. Draw client/server sequences for connection-oriented and connectionless service.
- [ ] Write the **iterative UDP Echo server** closed-book. Bind once, receive in a loop, reply with the actual received payload to the packet’s source, then wait for the next request.
- [ ] Write the **iterative TCP Max server on port 9999** closed-book. Agree on an array protocol (for example length followed by integers). Accept one client, read input, compute a maximum even for all-negative values, send it, close that client and continue accepting.
- [ ] Convert an iterative TCP server to a concurrent server by assigning a handler/thread or pool task to the accepted socket. Explain blocking, backlog, shared state and the downside of unbounded threads.
- [ ] Compare stateful and stateless designs. Explain Tic-Tac-Toe with the board supplied by the client on each request or state stored outside the request handler. TCP connection state and persisted application session state are distinct.

### Chapter 6 — Group communications

- [ ] Compare unicast, broadcast, multicast and anycast. Draw group membership and router replication. Explain multicast addresses, UDP, IGMP host/router membership, TTL, `SO_REUSEADDR` and what closing a `MulticastSocket` does.
- [ ] Write a Java multicast sender and listener. Bind the receiver to the shared port, join the group, receive and decode using datagram length, then leave and close. Explain how the sender addresses its packet and how sender TTL limits IP hops.
- [ ] Trace `SimpleMulticastReceiver.java`: group 230.0.0.0, port 4446, blocking reads, up to 10 datagrams and then leave.
- [ ] Trace `WhiteboardClient.java`: `SHAPE_LINE` / `SHAPE_CIRCLE` multicast to 230.0.0.0:4446, `CIRCLE:<username>` UDP telemetry to localhost:9876, listener thread versus Swing event dispatch thread, and snapshot iteration on `CopyOnWriteArrayList`. The source folder supplies the client and standalone receiver. The handout describes the telemetry server role.
- [ ] Define reliable multicast/broadcast (validity, integrity, agreement) and distinguish reliability from delivery order. Trace FIFO, causal and total order on small message timelines. Explain what loss, duplicates and a crashed sender change.

## Unit III — Distributed objects, peer-to-peer systems and algorithms

### Distributed objects, RPC and Java RMI

- [ ] Compare explicit message passing, RPC and object method invocation. Draw client stub/proxy, registry, remote reference, dispatch, marshalled arguments/results and invocation exceptions. Explain local vs remote call semantics and execution under failures.
- [ ] Write the RMI skeleton: interface extends `Remote`, remote method declares `RemoteException`, implement/export, bind/rebind under a service name, lookup and invoke. Distinguish ordinary serializable objects passed by value from exported remote objects passed by reference.
- [ ] Trace the Compute Engine example: `Compute` remote contract, `Task<T>` serializable contract, Pi/primes task created on client, task runs on server, result returned. Separate registry lookup from the subsequent call to the endpoint encoded in the stub.
- [ ] Explain the dynamic class-download demonstration with separate client/server classpaths, HTTP codebase and the class loader. Review the RMI Security Manager as taught, the handout’s Java 21 setup, distributed garbage collection (leases) and remote failure handling.

### Peer-to-peer systems and Chord

- [ ] Explain P2P middleware, routing overlays, centralized/hybrid versus decentralized designs, structured vs unstructured overlays and churn. Compare overlay routing to IP routing.
- [ ] Draw an m-bit consistent-hashing ring and assign keys to their successor, wrapping around zero. Trace what keys move when a node joins or leaves.
- [ ] Compute finger entries using `successor((n + 2^(i−1)) mod 2^m)`. Trace successor-only lookup versus closest-preceding-finger forwarding. State typical logarithmic routing and routing state in a healthy overlay.
- [ ] Explain `find_successor`, `join`, `stabilize`, `notify`, `fix_fingers`, and successor lists for failures. Walk through a join and stale finger example.

### Distributed algorithms and case studies

- [ ] **Paxos.** Explain safety vs liveness, proposer/acceptor/learner, majority quorum intersection, proposal numbers, prepare/promise and accept/accepted. Trace two competing proposals and why a proposer must carry the highest-numbered previously accepted value it learns.
- [ ] **Ordered multicast.** Distinguish receipt from delivery. Trace FIFO sequence numbers, causal delivery with vector timestamps and total ordering through a sequencer or an agreement-based ordering method. Separate ordering from reliability.
- [ ] **Replication and gossip.** Explain front ends, replica managers and epidemic propagation. Trace an update, gossip exchanges, duplicate tracking, eventual convergence and the role of consistency guarantees. Read Coulouris §18.4 for the gossip architecture.
- [ ] **Google MapReduce.** Trace input splits, map emitting intermediate key/value pairs, partition/shuffle/sort, reduce and output. Practice word count, explain local combining, task placement, re-execution and stragglers.
- [ ] **Lecture handout — mutual exclusion.** Review failure models/detectors, Lamport and vector clocks, safety/liveness/fairness, message cost and delay. Trace centralized coordinator, token ring, Ricart–Agrawala and Maekawa voting.
- [ ] **Lecture handout — leader election.** Define election safety/liveness, distinguish election from consensus, trace ring IDs and Bully ELECTION/OK/COORDINATOR exchanges, and compare failure assumptions and message costs. Both handout topics have dedicated material and fit Coulouris Ch. 15.

## Past-paper checklist

| Paper in the folder | Practice questions |
| --- | --- |
| 9 Oct 2026, labeled Minor I | Coulouris transparency with access/location/failure examples. DNS hierarchy, scalability and fault tolerance. MoM spatial/temporal decoupling. Async send + async receive and disadvantages (5 marks). Protobuf advantages (3 marks). |
| 29 Oct 2026, also labeled Minor I | Java `ServerSocket` and `Socket`. Multicast TTL, `SO_REUSEADDR` and `close()`. Stateful/stateless TCP Tic-Tac-Toe. Required Q4: design an iterative UDP server (3) and write only the iterative UDP Echo server (5). |
| 6 Nov 2026, labeled Minor II | `DatagramSocket` and `DatagramPacket` plus client/server difference. TCP backlog and system calls. Unicast/multicast/anycast and IGMP. Required Q4: iterative TCP Max server on 9999 (8). Paper recommends relevant Java snippets in explanations. |

## Revision order before 10 December

- [ ] **8 Dec:** Write UDP Echo and TCP Max without notes. Check packet length/reply destination, input framing, flush and per-client cleanup. Then revise Ch. 4–6 and run through both socket papers.
- [ ] **9 Dec:** Start with RMI and Chord. Do one Paxos trace, one ordering trace, one gossip trace and one MapReduce trace. Finish with Ch. 1–3 and the 9 Oct paper.
- [ ] **10 Dec, before the exam:** Recall the Java API signatures, redraw the DNS and RMI flows, and do one Chord finger-table lookup and one multicast ordering trace.

## File-by-file coverage

The folder contains **40 source files** (33 PDFs, five JPEGs and two Java files). The syllabus appears twice, with identical file hashes. Image-based PDFs were reviewed through rendered pages and OCR. The two full books were indexed for course-relevant sections and their remaining chapters are available as background reading.

| File | What it contains and where to use it |
| --- | --- |
| `6.Book_2012_Distributed systems _Couloris.pdf` | Full *Distributed Systems: Concepts and Design*, 5e. Use Ch. 1–4 for foundations, networking, IPC and multicast, Ch. 5 §§5.2–5.5 for request/reply, RPC and RMI, Ch. 6 for group communication and MoM, Ch. 7 §7.4 for processes/threads, Ch. 8–10 for objects, Web services and P2P overlays, Ch. 11 §11.6 for TLS and Ch. 13 §13.2 for DNS. Use Ch. 14 §14.4 (PDF pp. 625–627) for logical clocks, Ch. 15 §§15.2–15.5 (pp. 651–689) for mutual exclusion/election/ordering/consensus, Ch. 18 §18.4 (pp. 800–819) for gossip, Ch. 21 §21.5 (especially pp. 961–965) for Paxos/Chubby and §21.6 (pp. 974–981) for MapReduce. The remaining book also covers file systems, transactions, ubiquitous computing and multimedia. |
| `Architecting_Peer-to-Peer_Systems.pdf` | 10-slide Unit III overview of peer roles, central bottlenecks, P2P middleware, routing overlay versus IP routing, partitioned knowledge and churn. |
| `basics fo OS and Networking.pdf` | Liu intro slides. Examples and computing evolution pp. 1–25, software/UML/architecture pp. 26–34, network basics/DNS/ports/URLs pp. 35–66, processes, program types, thread code and races pp. 67–90. |
| `chapter 2.pdf` | Liu textbook Ch. 2. IPC primitives, event synchronization, threads/timeouts/deadlock, data representation and encoding, request/reply, HTTP, event and sequence diagrams. Last scan page is blank. |
| `Chapter-1-1.pdf` | Liu textbook Ch. 1. History, types and trade-offs pp. 1–11, OS/program types/Java thread examples pp. 12–20, network layers/IP/DNS/ports/data formats pp. 21–34, object orientation/UML/application architecture pp. 35–38. |
| `chapter-3.pdf` | Liu textbook Ch. 3. Uses an auction system to compare paradigms. Revise the message, client–server/P2P, middleware, RPC, objects, object space, mobile agent, network services and groupware diagrams and trade-offs. |
| `chapter-4.pdf` | Liu textbook Ch. 4. UDP and connected UDP examples pp. 3–16, Java TCP listeners/streams and middleware pp. 17–28, secure sockets/JSSE pp. 29–31. |
| `chapter-6.pdf` | Liu textbook Ch. 6. Group applications and reliability/ordering pp. 1–7, Java multicast and threaded room-style examples pp. 7–15, reliable multicast APIs pp. 15–16. |
| `chapter2 ml liu.pdf` | Liu Ch. 2 slides. IPC and sync modes pp. 2–20, encoding/XML/marshalling pp. 21–25, HTTP and event/sequence diagrams pp. 26–33. |
| `Characterization of Distributed Systems.pdf` | Coulouris Ch. 1 slides with examples, trends, resource sharing, challenges and transparency categories. Use pp. 14–15 for transparency. |
| `Chord.pdf` | Chord teaching deck. Hashing/joins/departures pp. 5–12, lookup/finger tables pp. 13–21, maintenance/failure pseudocode and complexity pp. 22–34. |
| `chordp2p.pdf` | Stoica et al. original Chord paper. Read §§3–5 for model, consistent hashing, routing and stabilization/failures. §6 supplies performance evidence. |
| `Chp3-DistrCompParadigms.pdf` | Liu Ch. 3 slides with diagrams for point-to-point and pub/sub middleware, RPC/RMI, object brokers and object spaces as well as message passing and client/server/P2P. Pair with the scanned Ch. 3 for the broader paradigm list. |
| `Distributed Computing Course Presentation.pdf` | Course outline, prerequisites/outcomes, all three units (pp. 5–7), class schedule, assessment and references. Also mentions state and activity diagrams. It describes a comprehensive final and names Liu as the primary text. |
| `Distributed Multicast Whiteboard & UDP Telemetry (1).pdf` | Whiteboard architecture, UDP vs TCP, multicast vs unicast and why Swing painting and the network listener use snapshot lists. Read with the Java files. |
| `Distributed_Leader_Election.pdf` | Election assumptions, safety/liveness, ring message traces and failure behavior, Bully messages/timeouts, cost and comparison. |
| `Distributed_Mutual_Exclusion (2).pdf` | Failure assumptions/detectors, Lamport/vector time, distributed critical-section criteria and four algorithms, with traces and cost comparisons. |
| `Distributed_Systems_Evolution.pdf` | Message passing, RPC/RMI, Web services (SOAP/REST), contemporary services and alternative architectures, viewed through coupling, bottlenecks and scale. |
| `dokumen.pub_java-threads-0596007825-9780596007829-1101121181-2452472492.pdf` | Oaks/Wong *Java Threads*. Thread creation/lifecycle pp. 29–55, synchronization/notification pp. 56–98, advanced concurrency pp. 99–160, Swing/collections pp. 161–185, scheduling/pools pp. 186–237 and threaded I/O servers pp. 238–262. Later chapters cover performance, parallelism and older utilities. |
| `Engineering_Java_RMI.pdf` | RMI internals, proxies, object semantics, Java interface/export/registry/client code pp. 7–10, dynamic class loading pp. 11 and distributed GC and pitfalls pp. 12–15. |
| `IPC_Foundations.pdf` | IPC topology, archetypal operations, blocking matrix/deadlock/timeout, cross-platform representation, marshalling, HTTP and event/sequence diagrams. |
| `Java_RMI_Compute_Engine_Guide.pdf` | Java 21 demonstration using shared `Compute`/`Task` contracts, Pi/primes, registry and HTTP-served codebase, classpath isolation, policy options and local/LAN operation. |
| `minor2.jpeg` | Paper dated **29 Oct**, printed as **Minor I**, including required iterative UDP Echo Java server. Use the printed heading and date to identify it. |
| `MK-PPT Chapter 7.pdf` | Peterson/Davie *Computer Networks: A Systems Approach*, Ch. 7 **End-to-End Data**. Presentation formatting pp. 5–32 (types, conversion, XDR/ASN.1/XML), multimedia/compression pp. 33–56 as background. |
| `Serialization in Java Tutorial.pdf` | Binary and XML examples. Rectangle/`Serializable`, Dog/`Externalizable`, object-stream read/write pp. 4–5, compatibility and field/reference behavior p. 6, JAXB annotations and marshalling pp. 7–9. |
| `SimpleMulticastReceiver.java` | Java multicast join → receive/decode in loop → leave/close. |
| `syllabus.jpeg` | Official unit/topic list used for checklist structure. |
| `The_Architecture_of_Scale.pdf` | Distributed-system constraints, event pipeline, physical models, resource sharing, middleware/openness, reliability/security/scalability, concurrency/QoS and transparency. |
| `The_Data_Motion_Blueprint.pdf` | Java native and text encoding costs, compact binary formats (including Protobuf, Avro and Thrift), zero-copy FlatBuffers, Fury and Arrow, Parquet/data shapes and end-to-end use cases. |
| `Web_Systems_Architecture.pptx.pdf` | Web case study. HTML, URL/URI, HTTP, MIME/content negotiation, static/dynamic and client-side generation, asynchronous requests, machine-to-machine interfaces and link failures. Last slide contains a class homework instruction. |
| `WhatsApp Image 2026-11-28 at 12.25.50 PM.jpeg` | Past paper dated **9 Oct**. Transparency/DNS/MoM plus compulsory IPC/Protobuf question. |
| `WhatsApp Image 2026-11-28 at 12.26.05 PM.jpeg` | Past paper dated **6 Nov**, Minor II. UDP/TCP/IGMP theory and compulsory iterative TCP Max server. |
| `WhiteboardClient.java` | Swing drawing events, multicast line/circle payloads, UDP unicast telemetry, background listener, snapshot lists and repaint. |
| `Unit2/chapter 5 and 6.pdf` | Ch. 5 pp. 2–49 with Daytime/Echo, advanced UDP Echo code p. 21, TCP/concurrent Echo and stateful/stateless examples. Ch. 6 pp. 50–89 with multicast semantics, ordering examples and Java multicast API/client code. |
| `Unit2/chapter4.pdf` | Liu Socket API slides. UDP and timeout/connected UDP pp. 8–21, TCP listener/data socket/streams pp. 22–31, middleware pp. 32–34, secure sockets/JSSE pp. 35–36. |
| `Unit2/Java_UDP_Blueprints.pdf` | Java UDP constructors, byte buffers, client/server code, Echo pp. 9–11, timeouts, peer filtering and `connect()` pp. 13–17. |
| `Unit2/Planetary_DNS_Blueprint.pdf` | Hierarchy, recursive/iterative resolution, resource and glue records, positive/negative caching, TTL, privacy and DoH/DoT. Use for Ch. 1 and the 9 Oct paper. |
| `Unit2/The_Network_Blueprint.pdf` | OS file descriptors, socket/bind/listen/accept/connect, TCP handshake/states/close, Java stream-mode server/client and iterative/concurrent implementations. |
| `Unit2/The_UDP_Blueprint.pdf` | UDP use cases, packet sizes/fragmentation, socket calls with/without `connect()`, server/client packet lifecycle. Practice the 1,472-byte example for Ethernet MTU 1,500 with a 20-byte IPv4 and 8-byte UDP header. |
| `Unit2/WhatsApp Image 2026-10-04 at 10.32.41 PM.jpeg` | Byte-for-byte duplicate of the syllabus image. |
