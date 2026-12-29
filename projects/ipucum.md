# What should survive a reconnect in İpucum?

[Open İpucum](https://ipucum.com/) · [Back to my profile](../README.md)

Ada and Ece are playing a timed word game. Ece taps **Pas** to skip, then her phone loses its connection. Ada is still thinking. When Ece returns, her turn should stay over, Ada should still have the rest of the round, and neither player should see the answer early.

This is the case I use to check where state belongs in İpucum, a multiplayer game platform I built for Turkish speakers.

## A player can finish before the room does

A skip changes one player’s status. The room tracks the phase of the round separately. I keep both in a Cloudflare Durable Object for that room. The browser sends an action over a WebSocket and the room decides whether it changes the game. After a change, the room saves its state and builds a separate view for each connected player.

```mermaid
sequenceDiagram
    participant A as Ada
    participant R as Room
    participant E as Ece
    E->>R: Skip this round
    R->>R: Record the skip
    R-->>A: Round still open, answer hidden
    R-->>E: Waiting for Ada
    Note over E: Connection drops
    E->>R: Reconnect in the same session
    R-->>E: Current round, skip still recorded
    A->>R: Skip this round
    R-->>A: Reveal the answer
    R-->>E: Reveal the answer
```

Sending an updated view lets a returning browser catch up without replaying every missed message. It also gives me a place to decide what each player can see. In an anagram round, for instance, one player can uncover a letter while the other still sees the original puzzle.

## Two checks against a local server

I ran these integration tests with a local Cloudflare Workers runtime and two WebSocket clients per room. Both passed.

| Scenario | What the test checked |
| --- | --- |
| Skip, disconnect and rejoin | The other player could keep playing with the answer hidden. The skip survived reconnection. Once both skipped, the answer appeared and neither earned points. The next round cleared both skips. |
| Use a hint, score and reopen the room | The second player’s puzzle stayed unchanged. Reopening the first player’s session preserved their identity and score, and the room still had exactly two players. When the host left, the remaining player became host. |

## The trade-off

Building a view per player costs more work on each update than sending one shared message. For small rooms I value the simpler recovery path and control over private hints. Before scaling to larger rooms, I would measure bytes sent per turn and time spent building those views.

The reconnect test waits for the other client to observe the skip **before** breaking the connection. It says nothing about a tap lost in transit. If the connection drops before the server receives an action, the returning player can only see the last state the room recorded.
