The smallest complete network program: it resolves a host name, connects, sends one HTTP request and prints the answer.

```c
#define FPL_IMPLEMENTATION
#define FPL_NO_WINDOW
#define FPL_NO_VIDEO
#define FPL_NO_AUDIO
#include <final_platform_layer.h>

int main(int argc, char **argv) {
    const char *hostName = (argc > 1) ? argv[1] : "example.com";
    const uint16_t httpPort = 80;
    if (!( | , )) {
        return 1;
    }

    // A name can stand for several IPv4 and IPv6 addresses, the first one that answers wins
     endpoints[8];
    size_t endpointCount = 0;
     networkSocket = ;
    bool isConnected = false;
    if ((hostName, httpPort, , endpoints, (endpoints), &endpointCount) == ) {
        size_t usableCount = (endpointCount, (endpoints));
        for (size_t endpointIndex = 0; endpointIndex < usableCount && !isConnected; ++endpointIndex) {
            const  *endpoint = &endpoints[endpointIndex];
            (endpoint->, , , &networkSocket);
            isConnected = (&networkSocket, endpoint) == ;
            if (!isConnected) {
                // A socket whose connect has failed cannot connect again
                (&networkSocket);
            }
        }
    }
    if (!isConnected) {
        ("Cannot connect to %s\n", hostName);
        ();
        return 1;
    }

    // HTTP/1.0: the server closes the connection after its answer
    char request[256];
    size_t requestLength = (request, sizeof(request), "GET / HTTP/1.0\r\nHost: %s\r\n\r\n", hostName);
    size_t sentSize = 0;
    (&networkSocket, request, requestLength, &sentSize);

    // Print everything until the server closes, then the receive returns fplNetworkResult_Closed
    char answer[1024];
    size_t receivedSize = 0;
    while ((&networkSocket, answer, sizeof(answer) - 1, , &receivedSize) == ) {
        answer[receivedSize] = 0;
        (answer);
    }

    (&networkSocket);
    ();
    return 0;
}
```

- [fplNetworkResolve()](Network-endpoints-and-name-resolution#ga50db770afea97aabab89dc43eeeb4fd7) returns the endpoints in the order the system prefers, often IPv6 first. Every attempt creates a socket of the family of its endpoint.
- Because the server ends the connection, [fplNetworkResult_Closed](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54ac7c2f7a346ed895e3580651b41fbd5eb) means the answer is complete, no length has to be read from the headers.
- A blocking send of a few bytes takes them all at once, larger data needs the loop of [Sending and receiving](TCP-Local-Stream-Sockets#section_category_network_tcp_data).

> **Note:** Plain HTTP only: FPL has no TLS, a server that answers on HTTPS only needs a TLS library on top of the socket.

Against the demo FPL_HTTPServer, set httpPort to 8080 and pass "localhost" as the argument.
