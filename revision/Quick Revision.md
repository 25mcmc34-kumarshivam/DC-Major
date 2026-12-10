# IE354 Distributed Computing — Quick Revision

Start with **UDP Echo** and **TCP Max**. For a 10-mark programming answer, state the protocol, give the requested Java classes, and finish with a dry run.

| Topic | Recall |
| --- | --- |
| UDP Echo | Bind once → receive → echo actual bytes to packet source → repeat |
| TCP Max | Listen on 9999 → accept → read count and integers → write max → close client |
| RMI | Remote contract → export → bind → lookup → invoke |
| Paxos | Prepare → majority promises → accept request carrying highest reported accepted value |

## UDP Echo

### Protocol and steps

UDP 9876. Client sends one UTF-8 datagram. Server binds once, receives, echoes its actual payload to its source, and repeats. Client uses an ephemeral port and a 3 s receive timeout.

### UdpEchoServer.java

```java
import java.net.*;
public class UdpEchoServer {
public static void main(String[] a) throws Exception {
try (DatagramSocket s = new DatagramSocket(9876)) {
byte[] b = new byte[65507];
while (true) {
DatagramPacket q = new DatagramPacket(b, b.length);
s.receive(q);
s.send(new DatagramPacket(q.getData(), q.getOffset(),
q.getLength(), q.getAddress(), q.getPort()));
}
}
}
}
```

### UdpEchoClient.java

```java
import java.net.*;
import java.nio.charset.StandardCharsets;
public class UdpEchoClient {
public static void main(String[] a) throws Exception {
try (DatagramSocket s = new DatagramSocket()) {
s.connect(InetAddress.getLoopbackAddress(), 9876);
s.setSoTimeout(3000);
byte[] b = "CAT".getBytes(StandardCharsets.UTF_8);
s.send(new DatagramPacket(b, b.length));
byte[] buf = new byte[1024];
DatagramPacket r = new DatagramPacket(buf, buf.length);
s.receive(r);
System.out.println(new String(r.getData(), r.getOffset(),
r.getLength(), StandardCharsets.UTF_8));
}
}
}
```

### Dry run and marks

Client :51000 sends CAT to :9876. Server reads 3 bytes and replies to :51000. Client prints CAT. Explain why getLength is used instead of buffer capacity. For the 29 Oct server-only PYQ, write only the server class and design.

## TCP Max

### Protocol and steps

TCP 9999. Client writes a positive count n, then n signed ints. Server accepts one client, reads and computes, sends one int, flushes, closes that client and repeats.

### TcpMaxServer.java

```java
import java.io.*;
import java.net.*;
public class TcpMaxServer {
static void handle(Socket c) throws IOException {
DataInputStream in = new DataInputStream(c.getInputStream());
DataOutputStream out = new DataOutputStream(c.getOutputStream());
int n = in.readInt();
if (n <= 0) throw new IOException("Invalid count");
int max = in.readInt();
for (int i = 1; i < n; i++) max = Math.max(max, in.readInt());
out.writeInt(max); out.flush();
}
public static void main(String[] a) throws IOException {
try (ServerSocket l = new ServerSocket(9999)) {
while (true) {
Socket accepted = l.accept();
try (Socket c = accepted) { handle(c); }
catch (IOException e) { System.err.println(e); }
}
}
}
}
```

### TcpMaxClient.java

```java
import java.io.*;
import java.net.*;
public class TcpMaxClient {
public static void main(String[] a) throws IOException {
try (Socket c = new Socket("localhost", 9999)) {
DataOutputStream out = new DataOutputStream(c.getOutputStream());
DataInputStream in = new DataInputStream(c.getInputStream());
int[] values = {-8, -4, -12};
out.writeInt(values.length);
for (int x : values) out.writeInt(x);
out.flush();
System.out.println(in.readInt());
}
}
}
```

### Dry run and marks

Client sends 3, -8, -4, -12. Max changes -8 -> -4 -> -4. Client prints -4. Use the first element to handle all-negative arrays. The listener stays open.

## TCP Echo and Daytime

### Protocol and steps

TCP 9000. Both sides use one UTF-8 newline-terminated line per reply. Echo client sends HELLO; server reads and returns it. In Daytime mode server sends the time immediately after accept and closes. Run each class separately; pass d to both for Daytime.

### TcpTextServer.java

```java
import java.io.*;
import java.net.*;
import java.time.Instant;
import static java.nio.charset.StandardCharsets.UTF_8;
public class TcpTextServer {
public static void main(String[] a) throws IOException {
boolean daytime = a.length > 0 && a[0].equals("d");
try (ServerSocket l = new ServerSocket(9000)) {
while (true) {
Socket accepted = l.accept();
try (Socket c = accepted) {
PrintWriter out = new PrintWriter(
new OutputStreamWriter(c.getOutputStream(), UTF_8), true);
BufferedReader in = new BufferedReader(
new InputStreamReader(c.getInputStream(), UTF_8));
String text = daytime ? Instant.now().toString() : in.readLine();
if (text != null) out.println(text);
} catch (IOException e) { System.err.println(e); }
}
}
}
}
```

### TcpTextClient.java

```java
import java.io.*;
import java.net.*;
import static java.nio.charset.StandardCharsets.UTF_8;
public class TcpTextClient {
public static void main(String[] a) throws IOException {
boolean daytime = a.length > 0 && a[0].equals("d");
try (Socket c = new Socket("localhost", 9000)) {
PrintWriter out = new PrintWriter(
new OutputStreamWriter(c.getOutputStream(), UTF_8), true);
BufferedReader in = new BufferedReader(
new InputStreamReader(c.getInputStream(), UTF_8));
if (!daytime) out.println("HELLO");
System.out.println(in.readLine());
}
}
}
```

### Dry run

Echo prints HELLO. Daytime prints an ISO timestamp. Auto-flushing println ends the line and sends it. UDP Daytime replies with time after receiving a datagram.

## Coding variants

### Concurrent TCP Max server

Compile with TcpMaxServer.java. A fixed pool handles each accepted connection independently. This example uses an unbounded work queue. A production service needs a queue limit and overload policy.

```java
import java.net.*;
import java.io.*;
import java.util.concurrent.*;
public class ConcurrentMax {
public static void main(String[] a) throws IOException {
ExecutorService pool = Executors.newFixedThreadPool(4);
try (ServerSocket listener = new ServerSocket(9999)) {
while (true) {
Socket accepted = listener.accept();
pool.execute(() -> {
try (Socket c = accepted) {
c.setSoTimeout(5000);
TcpMaxServer.handle(c);
} catch (IOException e) { System.err.println(e); }
});
}
} finally { pool.shutdown(); }
}
}
```

### UDP Max variant - replace Echo reply logic

Keep the UDP server loop. Agree on UTF-8 whitespace-separated integers in one request datagram. Reply with the maximum as UTF-8 text.

```java
String text = new String(q.getData(), q.getOffset(),
q.getLength(), StandardCharsets.UTF_8).trim();
String reply;
try {
String[] nums = text.split("\\s+");
int max = Integer.parseInt(nums[0]);
for (int i = 1; i < nums.length; i++)
max = Math.max(max, Integer.parseInt(nums[i]));
reply = Integer.toString(max);
} catch (NumberFormatException e) { reply = "ERROR"; }
byte[] r = reply.getBytes(StandardCharsets.UTF_8);
s.send(new DatagramPacket(r, r.length,
q.getAddress(), q.getPort()));
```

### TCP Sum variant

Keep the count + n integers protocol. Initialize sum to 0 and add all n values. For a long result, server uses writeLong and client uses readLong.

## Java multicast

Arguments: receive or send, then interface name. Start the receiver first. Example group is 230.0.0.0:4446.

```java
import java.net.*;
import java.nio.charset.StandardCharsets;
public class GroupChat {
public static void main(String[] a) throws Exception {
if (a.length != 2) throw new IllegalArgumentException();
NetworkInterface nic = NetworkInterface.getByName(a[1]);
if (nic == null) throw new IllegalArgumentException();
InetSocketAddress group =
new InetSocketAddress("230.0.0.0", 4446);
if (a[0].equals("send")) {
try (MulticastSocket s = new MulticastSocket()) {
s.setNetworkInterface(nic);
s.setTimeToLive(1);
byte[] b = "DRAW".getBytes(StandardCharsets.UTF_8);
s.send(new DatagramPacket(b, b.length, group));
}
} else {
try (MulticastSocket s = new MulticastSocket(null)) {
s.setReuseAddress(true);
s.bind(new InetSocketAddress(group.getPort()));
s.joinGroup(group, nic);
try {
s.setSoTimeout(15000);
byte[] b = new byte[1024];
DatagramPacket q = new DatagramPacket(b, b.length);
s.receive(q);
System.out.println(new String(q.getData(), q.getOffset(),
q.getLength(), StandardCharsets.UTF_8));
} finally { s.leaveGroup(group, nic); }
}
}
}
}
```

### Multicast theory

Unicast: one endpoint. Multicast: joined group. Anycast: routing selects one instance sharing an address. IGMP reports and tracks IPv4 membership on the local link. TTL 1 confines traffic to that link. Set SO_REUSEADDR before bind. close releases the socket and its memberships. leaveGroup retains the socket. Whiteboard: drawings multicast, telemetry unicast.

## Java RMI

Shared contract, exported implementation, registry and client in one file. Run with s for server, then without arguments for client.

```java
import java.rmi.*;
import java.rmi.registry.*;
import java.rmi.server.*;
import java.util.concurrent.CountDownLatch;
public class RmiMarks {
public interface Marks extends Remote {
int getMarks(int id) throws RemoteException;
}
static class Service implements Marks {
public int getMarks(int id) {
return id == 101 ? 85 : -1;
}
}
private static final Marks SERVICE = new Service();
public static void main(String[] a) throws Exception {
if (a.length > 0 && a[0].equals("s")) {
Registry r = LocateRegistry.createRegistry(1099);
Marks stub = (Marks)
UnicastRemoteObject.exportObject(SERVICE, 0);
r.rebind("Marks", stub);
new CountDownLatch(1).await();
} else {
Registry r = LocateRegistry.getRegistry("localhost", 1099);
Marks m = (Marks) r.lookup("Marks");
System.out.println(m.getMarks(101));
}
}
}
```

### RMI exam points

Remote contract -> implement -> export -> bind -> lookup -> invoke. The registry returns the stub. Invocations go to the exported object. Ordinary serializable objects pass by value. Exported remote objects pass as references. A failed reply can leave execution uncertain.

### RPC vs RMI and Compute Engine

RPC invokes a remote procedure. RMI invokes a method on a named remote object reference. The stub marshals arguments. Compute Engine receives a serializable Task by value, runs execute on the server, and returns the result. In the course demo, the codebase can supply missing class bytecode.

## Core theory and minor questions

### TCP sockets and backlog

ServerSocket listens on a known TCP port. accept returns a separate connected Socket. Use its streams for request and reply. socket -> bind -> listen -> accept on the server, connect on the client. Backlog is the requested pending-connection queue capacity. Actual behavior depends on the OS. TCP needs framing, such as a length prefix or newline. UDP preserves datagram boundaries.

### Datagram API and server styles

DatagramSocket is the UDP endpoint. DatagramPacket carries bytes, offset, actual length and remote address/port. On receive those fields identify the sender. Server binds a known port; typical client uses an ephemeral port. Iterative handles one exchange at a time. Concurrent dispatches to workers.

### Stateful vs stateless Tic-Tac-Toe

A stateful handler remembers the board and turn. A stateless worker accepts the full board with the move, validates it and returns the new board. Alternatively, use game ID and expected version to load and atomically update a shared store. TCP connection state is separate from application state.

### Async IPC and deadlock

A blocking call may wait for its operation. An async call can return with work pending and reports completion later. Local send completion does not confirm remote processing. Async receive needs pending-operation tracking, synchronization, and careful polling if used. If both block on receive before send, neither progresses. Correct the order and use timeouts to bound waits.

### MoM and Protobuf

MoM queues or topics route messages. Spatial decoupling: address a queue, not a consumer. Temporal decoupling: retain a message while consumer is offline. Protobuf uses compact numeric tags and varints, generated codecs across languages, and compatible schema evolution with stable field numbers.

## Foundations and Unit III

### Transparency and DNS

Access: same operations on local/remote files. Location: same hostname after server move. Failure: backup replica completes the read. DNS: resolver follows root -> TLD -> authority referrals. Delegation distributes responsibility. TTL-bounded caches reduce load. Multiple authorities and unexpired caches help during outages.

### Chord lookup

Keys belong to the first node at or clockwise after the key. Finger start i = (n + 2^(i-1)) mod 2^m. Store successor of the start. Ring 0-7, nodes 1/4/6: key 5 -> 6; key 7 wraps to 1; node 1 fingers 4/4/6. Lookup 5 from 1 forwards to 4, which reports 6. Stabilization repairs neighbors; successor lists help after failures.

### Paxos and ordered multicast

Prepare -> majority promises -> carry highest previously accepted value reported, if any -> accept request -> chosen on majority acceptance. A/B accepted X; later B/C report X from B, so carry X if it is the highest reported. FIFO preserves one sender; causal respects dependencies; total gives all receivers a common relative order. Hold y if it depends on x and x is not delivered.

### Gossip and MapReduce

Gossip: A accepts update, B later learns it, then C. Track duplicate IDs and reconcile conflicts. Reads can be stale until convergence. Map emits (word,1); shuffle groups by key; reduce sums. A failed worker task can be rerun.

### Election and mutual exclusion

Ring election circulates IDs. Bully contacts higher IDs and announces if none answers. Mutual exclusion: one process in critical section. Coordinator grants, token holder enters, Ricart-Agrawala requests all peers, Maekawa uses intersecting voting sets.
