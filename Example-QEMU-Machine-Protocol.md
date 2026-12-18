### Table of Contents

- [Messages](#section_category_network_qmp_messages)
- [The code](#section_category_network_qmp_code)

The QEMU machine protocol (QMP) controls a running virtual machine: query its state, pause it, plug devices, quit it. QEMU offers it on a local socket or over TCP, e.g. with **-qmp unix:/tmp/qmp.sock,server=on,wait=off** or **-qmp tcp:127.0.0.1:4444,server=on,wait=off**.

This example connects with retries while QEMU is still starting, reads the greeting, negotiates the capabilities and asks for the state of the machine.

# <a name="section_category_network_qmp_messages"></a> Messages

QMP messages are JSON objects without any other framing, QEMU ends them with "\\r\\n". The example splits the stream into objects by counting braces outside of strings, which is all a client needs to tell the messages apart:

- The greeting has the key "QMP".
- A reply has "return" or "error".
- An event has "event" and can arrive at any time, also between a command and its reply.

# <a name="section_category_network_qmp_code"></a> The code

```c
#define FPL_IMPLEMENTATION
#define FPL_NO_WINDOW
#define FPL_NO_VIDEO
#define FPL_NO_AUDIO
#include <final_platform_layer.h>

#include <string.h> // strstr

typedef struct QmpConnection {
     networkSocket;
    char pending[4096];
    size_t pendingSize;
} QmpConnection;

// Connects to the socket, retrying for a while because QEMU may still be starting
static bool QmpConnect(QmpConnection *qmp, const  *endpoint, const uint32_t retrySeconds) {
     startTime = ();
    for (;;) {
        // A socket whose connect has failed cannot connect again, every attempt gets a new one
        (endpoint->, , , &qmp->networkSocket);
        if ((&qmp->networkSocket, endpoint) == ) {
            (&qmp->networkSocket, , 5000);
            return true;
        }
        (&qmp->networkSocket);
         now = ();
        if ((startTime, now) >= (double)retrySeconds) {
            return false;
        }
        (250);
    }
}

// Reads the next complete JSON object into the target, the bytes behind it stay for the next call
static bool QmpReadObject(QmpConnection *qmp, char *target, const size_t maxTargetSize) {
    for (;;) {
        int depth = 0;
        bool inString = false;
        bool isEscaped = false;
        size_t objectStart = 0;
        for (size_t index = 0; index < qmp->pendingSize; ++index) {
            char c = qmp->pending[index];
            if (inString) {
                if (isEscaped) {
                    isEscaped = false;
                } else if (c == '\\') {
                    isEscaped = true;
                } else if (c == '"') {
                    inString = false;
                }
            } else if (c == '"') {
                inString = true;
            } else if (c == '{') {
                if (depth++ == 0) {
                    objectStart = index;
                }
            } else if (c == '}' && --depth == 0) {
                size_t objectSize = index + 1 - objectStart;
                if (objectSize >= maxTargetSize) {
                    return false;
                }
                (qmp->pending + objectStart, objectSize, target);
                target[objectSize] = 0;
                memmove(qmp->pending, qmp->pending + index + 1, qmp->pendingSize - index - 1);
                qmp->pendingSize -= index + 1;
                return true;
            }
        }
        // No complete object yet, the stream delivers the rest in later receives
        size_t receivedSize = 0;
        size_t freeSize = sizeof(qmp->pending) - qmp->pendingSize;
        if (freeSize == 0 || (&qmp->networkSocket, qmp->pending + qmp->pendingSize, freeSize, , &receivedSize) != ) {
            return false;
        }
        qmp->pendingSize += receivedSize;
    }
}

static bool QmpSend(QmpConnection *qmp, const char *command) {
    size_t length = (command);
    size_t offset = 0;
    while (offset < length) {
        size_t sentSize = 0;
        if ((&qmp->networkSocket, command + offset, length - offset, &sentSize) != ) {
            return false;
        }
        offset += sentSize;
    }
    return true;
}

// Sends a command and reads until its reply, events in between are printed
static bool QmpExecute(QmpConnection *qmp, const char *command, char *reply, const size_t maxReplySize) {
    if (!QmpSend(qmp, command)) {
        return false;
    }
    while (QmpReadObject(qmp, reply, maxReplySize)) {
        if (strstr(reply, "\"event\"") != ) {
            ("Event: %s\n", reply);
            continue;
        }
        return true;
    }
    return false;
}

int main(int argc, char **argv) {
    (void)argc;
    (void)argv;
    if (!( | , )) {
        return 1;
    }
     endpoint;
    ("/tmp/qmp.sock", &endpoint);

    QmpConnection qmp = ;
    char message[4096];
    if (QmpConnect(&qmp, &endpoint, 10) && QmpReadObject(&qmp, message, sizeof(message))) {
        ("Greeting: %s\n", message);
        // Nothing but qmp_capabilities is accepted before the negotiation
        if (QmpExecute(&qmp, "{\"execute\": \"qmp_capabilities\"}\n", message, sizeof(message)) &&
            QmpExecute(&qmp, "{\"execute\": \"query-status\"}\n", message, sizeof(message))) {
            ("Status: %s\n", message);
        }
    }
    (&qmp.networkSocket);
    ();
    return 0;
}
```

> **Note:** Over TCP the endpoint comes from
> 
> [fplNetworkParseEndpoint()](Network-endpoints-and-name-resolution#ga285bd0c09bd93213d34f43a736b12721)
> with "127.0.0.1:4444" instead, the rest stays the same.

After "quit", QEMU often ends the connection right after its SHUTDOWN event, before the reply has gone out. A client that sends "quit" should take a closed or reset connection as success.

The demos FPL_NetworkClient (option –qmp) and FPL_NetworkHost (option –mode qmp, an imitation of the QMP server) show the same in full.
