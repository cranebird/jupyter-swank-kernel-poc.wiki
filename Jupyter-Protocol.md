## Jupyter message specification 5.3 (https://jupyter-client.readthedocs.io/en/stable/messaging.html#message-header)

## General Message Format

| component | description | type | information |
----|----|----|----
| Message Header | message header | dict |  msg_id, session, username, date, msg_type, version|
| Parent header | | dict | empty dict unless parent | 
| Metadata | | dict | | 
| Content | | dict | |
| Buffers | | list of additional binary buffers | see comm message |

## The Wire Protocol (https://jupyter-client.readthedocs.io/en/stable/messaging.html#wire-protocol)

| No. | component | Note |
----|----|----
| 1   | uuid | zmq identity |
| 2   | <IDS&vert;MSG> | delimiter |
| 3   | HMAC signature | |
| 4   | Message Header | serialized |
| 5   | Parent Header | serialized |
| 6   | Metadata | serialized |
| 7   | Content | serialized |
| 8   | Buffers | extra raw data buffers |

# Messages
## python3-ipykernel 5.2.0-1  

see /usr/lib/python3/dist-packages/ipykernel

| msg_type | key | deprecated |
----|----|----
| ```execute_request``` | | False |
| ```complete_request``` | | False |
| ```inspect_request``` | | False |
| ```history_request``` | | False |
| ```comm_info_request``` | | False |
| ```kernel_info_request``` | | False |
| ```connect_request``` | | False |
| ```shutdown_request``` | | False |
| ```is_complete_request``` | | False |
| ```apply_request``` | | True |
| ```clear_request``` | | True |
| ```abort_request``` | | True |

| msg_type | channel | ZeroMQ Pattern | Note |
----|----|----|----
| ```execute_request, execute_reply``` | shell | ROUTER/DEALER | |
| ```inspect_request, inspect_reply``` | shell | ROUTER/DEALER | |
| ```complete_request, complete_reply``` | shell | ROUTER/DEALER | |
| ```history_request, history_reply``` | shell | ROUTER/DEALER | |
| ```is_complete_request, is_complete_reply``` | shell | ROUTER/DEALER | |
| ```connect_request, connect_reply``` | shell | ROUTER/DEALER | |
| ```comm_info_request, comm_info_reply``` | shell | ROUTER/DEALER | |
| ```kernel_info_request, kernel_info_reply``` | shell | ROUTER/DEALER | |
| ```shutdown_request, shutdown_reply``` | control | ROUTER/DEALER | |
| ```interrupt_request, interrupt_reply``` | control | ROUTER/DEALER | |
| ```debug_request, debug_reply``` | control | ROUTER/DEALER | |
| ```stream``` | IOPub | PUB/SUB | |
| ```display_data``` | IOPub | PUB/SUB | |
| ```update_display_data``` | IOPub | PUB/SUB | |
| ```execute_input``` | IOPub | PUB/SUB | |
| ```execute_result``` | IOPub | PUB/SUB | |
| ```error``` | IOPub | PUB/SUB | |
| ```status``` | IOPub | PUB/SUB | Kernel status |
| ```clear_output``` | IOPub | PUB/SUB | |
| ```debug_event``` | IOPub | PUB/SUB | |
| ```input_request, input_reply``` | stdin | ROUTER/DEALER | |
| heartbeat? |  | REQ/REP | ping/pong |
| ```comm_open, comm_close``` | Shell, IOPub |  | Custom Message; Kernel listens on shell channel, frontend listens on IOPub channel |
| ```comm_msg``` | Shell, IOPub |  | Custom Message; Kernel listens on shell channel, frontend listens on IOPub channel |



| ```payload```?? | shell | ROUTER/DEALER | deprecated, tiger frontend action from the kernel |






