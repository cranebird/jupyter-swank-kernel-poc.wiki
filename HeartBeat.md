# HeartBeat

/usr/lib/python3/dist-packages/ipykernel/heartbeat.py

https://jupyter-client.readthedocs.io/en/stable/messaging.html#heartbeat-for-kernels

> Clients send ping messages on a REQ socket, which are echoed right back from the Kernel’s REP socket. These are simple bytestrings, not full JSON messages described above.

```commonlisp
CL-USER> (in-package :j)
#<PACKAGE "JUPYTER">
J> *running-kernel*
#<SWANK-KERNEL:KERNEL common-lisp 0.1 tcp://127.0.0.1 shell:39903 stdin:32953 iopub:51001 control:40541 hb:51983>
J> (pzmq:with-socket socket :req
     (pzmq:connect socket "tcp://127.0.0.1:51983")
     (pzmq:send socket "hi")
     (pzmq:recv-string socket))
"hi"
NIL
```