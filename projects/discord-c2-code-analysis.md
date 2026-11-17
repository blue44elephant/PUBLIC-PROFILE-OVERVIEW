# Discord-mediated C2: source analysis

This note summarizes static inspection of the local C++ text sample. The program was not compiled or executed. The diagram explains the communication model without reproducing the execution payload, message syntax, credentials, or API request details.

## Communication model

```text
                 CONTROLLED, AUTHORIZED LABORATORY

  +--------------------+          +--------------------------+
  | Research operator  |          | Discord service          |
  |                    |--------->|                          |
  | Submits a test     | message  | Stores channel messages  |
  | request            |          | and accepts API requests |
  +--------------------+          +------------+-------------+
            ^                                 ^
            |                                 |
            | reads response                  | HTTPS
            |                                 | authenticated requests
            |                    +------------+-------------+
            |                    | Laboratory Windows client|
            |                    |                          |
            |                    | Repeatedly retrieves     |
            |                    | a recent message         |
            |                    +------------+-------------+
            |                                 |
            |                                 v
            |                    +--------------------------+
            |                    | Message interpretation   |
            |                    |                          |
            |                    | Checks message content   |
            |                    | and recent-message state |
            |                    +------------+-------------+
            |                                 |
            |                       TRUST BOUNDARY
            |                 remote text -> local authority
            |                                 |
            |                                 v
            |                    +--------------------------+
            |                    | Local action and output  |
            |                    |                          |
            |                    | Uses the client's Windows|
            |                    | permissions; collects    |
            |                    | text produced by action  |
            |                    +------------+-------------+
            |                                 |
            |                                 v
            |                    +--------------------------+
            |                    | Response construction    |
            |                    |                          |
            |                    | Formats captured text    |
            |                    | for an outbound response |
            |                    +------------+-------------+
            |                                 |
            |                                 | HTTPS submission
            |                                 v
            |                    +--------------------------+
            +--------------------| Discord response message |
                                 +--------------------------+

              The retrieval loop repeats after a delay.
```

## What the inspected code does

The tool has three broad responsibilities. A networking helper creates Windows Internet handles, prepares an authenticated HTTPS request, reads response bytes, and closes the handles. The main loop retrieves a recent message, extracts identifying and content fields, and decides whether to dispatch a local action. A separate routine collects text from that action and submits a response through the same communication service.

The client initiates the network requests. Incoming instructions reach it through responses to its polling requests; the source does not show a separate inbound listening service. The most consequential transition occurs when remotely supplied message content becomes input to a local operating-system action. That action inherits the client's existing permissions; the communication service does not itself grant Windows privileges.


[Project overview](discord-c2-research.md) · [Portfolio](../README.md)
