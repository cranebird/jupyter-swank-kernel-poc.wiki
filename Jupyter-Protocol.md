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
