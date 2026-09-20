# Account Safety and Responsible Automation

`whatsapp-rust` is an unofficial implementation of the WhatsApp Web protocol. It is not affiliated with, endorsed by, or supported by WhatsApp or Meta.

Using unofficial clients may violate WhatsApp's Terms of Service and can result in temporary restrictions or permanent account suspension.

There is no configuration, delay, proxy, fingerprint, or sending pattern that can guarantee an account will not be restricted.

This page focuses on reducing avoidable risk and building responsible messaging applications. It is not an "anti-ban" guide and does not describe methods for bypassing WhatsApp's enforcement systems.

> If uninterrupted commercial messaging is a hard requirement, use the official WhatsApp Business Platform.

## Start with the recipient, not the rate limit

Account-safety discussions often turn into questions such as:

* How many messages can I send per minute?
* How long should I wait between messages?
* How old should a number be before using it?
* Should I simulate typing?
* Does a residential IP help?
* How many reports cause a ban?

There are no reliable universal answers to these questions.

WhatsApp uses multiple signals and changes its abuse-detection systems over time. A rate that appears to work for one account, workload, or recipient population is not evidence that the same rate is safe elsewhere.

A more useful question is:

> Does the recipient expect and want this message?

An application replying to an active conversation is fundamentally different from one contacting thousands of unrelated numbers for the first time.

Design around that difference.

## Prefer user-initiated conversations

The lowest-risk automation model is reactive:

1. A person intentionally starts the conversation.
2. Your application processes the message.
3. It sends a relevant response.
4. Further messages remain related to that conversation.

For bots, support systems, personal integrations, and similar applications, this should usually be the default.

A `wa.me` link, QR code, website button, or another explicit entry point can let users initiate conversations themselves.

Do not turn a list of phone numbers into an outreach list simply because the protocol allows you to address them.

### Commercial messaging

For business communication, explicit consent should be treated as a requirement rather than an optimization.

Store enough information to answer:

* who consented;
* when they consented;
* what kind of messages they agreed to receive;
* where that consent was collected;
* whether they later opted out.

If proactive commercial messaging is central to the product, the official WhatsApp Business Platform is the appropriate interface.

Consent does not make an unofficial client officially supported.

## Honor opt-outs immediately

If someone asks not to receive further messages, stop messaging them.

Do not require a specific phrase such as `STOP` unless your product uses one as an additional convenience. A clear natural-language request should be enough.

A simple application-level model can look like this:

```text
recipient
├── allowed
├── opted_out
├── temporarily_suppressed
└── blocked_by_application
```

Check this state before work enters the outbound queue, rather than after a message has already been prepared.

Opt-out state should survive restarts and reconnects.

## Do not use scraped, purchased, or unrelated contact lists

Avoid workflows built around:

* purchased phone-number databases;
* scraped numbers;
* numbers collected for an unrelated purpose;
* automatic discovery followed by unsolicited messaging;
* adding people to groups without their consent.

The fact that a number is registered on WhatsApp does not imply permission to contact it.

Phone-number lookup should not become lead generation.

## New-recipient fan-out matters

Total message volume alone is a poor way to describe account behavior.

Sending ten messages inside one active conversation is not equivalent to starting ten conversations with ten unrelated recipients.

Track new-recipient fan-out separately from total outbound traffic.

Useful metrics include:

```text
outbound_messages_total
outbound_unique_recipients
outbound_new_recipients
user_initiated_conversations
application_initiated_conversations
opt_outs
send_failures
duplicate_sends
retry_attempts
nack_reasons
rate_limit_events
reconnects
```

There is intentionally no recommended universal threshold here.

Set application limits according to the workload you actually need, and keep enough margin that a bug, import job, or retry loop cannot suddenly contact a large population.

## Put an outbound queue in front of automation

Protocol support for sending a message does not mean every part of an application should be able to send immediately.

For non-trivial outbound traffic, use admission control before messages reach the client.

Consider limits at multiple levels:

```text
account
  └── conversation
        └── recipient
```

Useful controls include:

* bounded concurrency;
* per-account limits;
* per-conversation limits;
* limits on new-recipient fan-out;
* bounded retries;
* exponential backoff for transient failures;
* a circuit breaker when failures rise suddenly;
* persistent opt-out checks before delivery.

These controls are useful for reliability as well as account safety.

A bug should not be able to turn a normal bot into a high-volume sender within seconds.

### The internal resend limiter is not a general sending limit

`whatsapp-rust` contains a per-chat outbound **resend** rate limiter.

Its purpose is to control protocol retry traffic when messages need to be resent.

It is not a rate limiter for normal application messages and should not be treated as an account-wide messaging policy.

Applications that need outbound admission control should implement it above the client.

## Make message handling idempotent

One of the easiest ways for a legitimate bot to behave like a spammer is a retry or event-processing bug.

The same incoming event should not accidentally generate the same outgoing message multiple times.

Where appropriate, persist processed message IDs or another stable operation key:

```text
incoming message
       │
       ▼
already processed?
   │          │
  yes        no
   │          │
 ignore    execute
              │
              ▼
          mark done
```

This matters especially around:

* reconnects;
* offline synchronization;
* worker restarts;
* webhook redelivery;
* retry queues;
* database transaction failures.

A retry policy should retry an operation because the failure is known to be retryable, not merely because the operation failed.

Always put a hard upper bound on retries.

## Do not retry restrictions aggressively

When the server refuses an operation, repeatedly retrying it can turn one rejected action into hundreds of rejected actions.

Separate failures into categories:

```text
transient transport failure
    -> retry with bounded backoff

explicit rate limiting
    -> reduce pressure and wait

message or conversation cap
    -> stop the affected class of sends

authentication or session failure
    -> repair the session

invalid request
    -> fix the request

unknown refusal
    -> stop and investigate before retrying
```

Do not automatically reconnect, re-pair, change networks, rotate accounts, or recreate sessions simply because an operation was rejected.

Those actions can destroy useful diagnostic state without addressing the real cause.

## Interpret protocol errors in context

Do not copy numeric error interpretations from another WhatsApp library and assume they mean the same thing everywhere.

Different projects may classify the same protocol behavior differently, and third-party documentation sometimes assigns broader meanings to codes than the protocol evidence supports.

For example, the current `whatsapp-rust` implementation maps:

```text
475 -> NewChatMessagesCapped
```

This is a meaningful signal that new-chat messaging has been capped.

`463` is handled as a missing token condition in the current implementation. It may appear in situations associated with reach-out restrictions, but the code alone is not sufficient to diagnose an account restriction.

The important rule is:

> Interpret the full stanza, operation, error class, client state, and surrounding logs instead of diagnosing an account from a single number.

Protocol behavior also changes over time.

Treat these mappings as implementation knowledge for the version you are running, not permanent API guarantees.

## Treat rate limits as backpressure

An explicit rate-limit response should cause less traffic, not more.

`whatsapp-rust` already applies additional reconnect backoff when the stream is rate limited.

Application logic should cooperate with that behavior instead of continuing to generate outbound work at the same rate.

If a queue keeps growing while the client is restricted, consider stopping producers as well as consumers.

Backpressure should travel upstream.

## Typing indicators are UX, not an account-safety mechanism

Some third-party guides recommend sequences such as:

```text
seen
typing
random sleep
stop typing
send
```

Do not treat this as a protection mechanism.

Typing behavior can be part of normal client behavior, but generating fake typing events does not make unwanted automation legitimate.

`whatsapp-rust` supports chat state because chat state is part of the protocol.

Use it when it truthfully represents application state.

For example, an assistant may start a typing indicator while it is actually generating a response.

Do not generate typing activity solely to imitate a human user.

## Random delays do not make unwanted traffic acceptable

Jitter can be useful engineering.

It can help:

* prevent thundering herds;
* distribute scheduled work;
* reduce retry synchronization;
* smooth queue consumption.

That is different from adding random delays to disguise automation.

Avoid treating the following as account-safety techniques:

* inserting random spaces into messages;
* slightly rewriting identical unsolicited messages;
* varying delays to imitate human behavior;
* generating fake presence activity;
* cycling profile information;
* rotating accounts after restrictions;
* rotating proxies to avoid enforcement.

These techniques do not create consent or make an unwanted message useful.

If a workflow depends on hiding what it is doing from abuse-detection systems, redesign the workflow.

## IP addresses and proxies

Network reputation can be one of many signals used by abuse-detection systems.

That does not make IP rotation a reliable mitigation.

Use proxies when your infrastructure genuinely requires them, not as an account-safety strategy.

Prefer stable, well-operated infrastructure and avoid unnecessary reconnects or network churn.

Changing an IP address does not reset account history, recipient feedback, messaging patterns, or other server-side information.

## New and recycled phone numbers

A newly registered number has little account history.

A recycled phone number may also carry history that the current owner cannot inspect.

Both are reasons to be conservative, but there is no reliable universal schedule such as:

```text
wait 24 hours
warm up for 7 days
send exactly N messages per day
```

Do not manufacture artificial conversations to build reputation.

Start with the workload the account legitimately exists to perform.

Increase capacity only when real demand requires it.

## Keep identity information accurate

For business use, account and profile information should accurately identify the organization users are interacting with.

This helps recipients understand who contacted them.

Do not confuse this with claims such as:

```text
a profile picture lowers the chance of a ban
```

There is no public universal scoring formula that supports claims like this.

Accurate identity is useful because it improves transparency, not because it manipulates a hidden score.

## There is no public banned-word list

Do not build safety logic around rumored words that supposedly trigger restrictions.

What matters is the nature of the communication and whether it falls into spam, fraud, abuse, impersonation, or other prohibited behavior.

Changing:

```text
payment
```

into:

```text
paym ent
```

does not make an otherwise abusive workflow acceptable.

Design around legitimate content, not keyword evasion.

## Reports and blocks matter

Negative recipient feedback matters.

Applications cannot observe the complete set of signals WhatsApp has about an account, so a local "ban score" should not be treated as equivalent to WhatsApp's internal systems.

Avoid rules such as:

```text
3% reports = ban
```

or:

```text
5 reports = ban
```

unless such limits are explicitly documented for the system you are using.

The practical conclusion is simpler:

Recipients who did not expect a message are more likely to reject it.

Reduce unwanted messaging instead of estimating how much negative feedback an account can survive.

## Watch for operational warning signs

Account safety should be observable.

Alert on sudden changes in:

* rejected sends;
* rate-limit responses;
* NACK reason distribution;
* new-recipient fan-out;
* retries;
* duplicate sends;
* reconnect frequency;
* authentication failures;
* queue depth;
* opt-outs.

A change in the pattern is usually more useful than a single isolated error.

For example:

```text
normal:
  occasional transient failures

incident:
  hundreds of failures within minutes
  retries increasing
  queue still accepting new work
```

The second case should trip a circuit breaker.

## Add a circuit breaker

Applications with automated outbound messaging should be able to stop themselves.

Possible triggers include:

* a large increase in send failures;
* repeated rate-limit responses;
* repeated new-chat caps;
* retry volume above normal levels;
* an unexpected increase in new recipients;
* duplicate-send detection;
* loss of authentication state.

A simple state model might look like:

```text
NORMAL
  |
  | unusual failure rate
  v
DEGRADED
  |
  | threshold exceeded
  v
PAUSED
```

`PAUSED` should prevent new outbound work while preserving enough state for diagnosis.

Manual intervention can then determine whether sending should resume.

## Preserve evidence during incidents

When something goes wrong, avoid destroying the information needed to understand it.

Preserve:

* relevant client logs;
* server error codes;
* NACK reasons;
* recent outbound volume;
* unique-recipient counts;
* retry counts;
* reconnect history;
* application deployment history;
* queue state.

Do not immediately delete the database, unlink the device, or recreate the session unless there is a clear reason to do so.

## When an account is restricted

Stop outbound automation first.

Do not immediately:

* re-pair the account;
* create replacement sessions;
* switch proxies repeatedly;
* move the same workload to another number;
* replay the failed queue against another account.

Determine what actually happened.

Check:

1. the exact server response;
2. the affected operation;
3. whether existing conversations still work;
4. whether only new conversations are affected;
5. whether a retry loop occurred;
6. recent unique-recipient volume;
7. reconnect and authentication history;
8. whether a recent deployment changed sending behavior.

If WhatsApp presents an account review flow, use the official review mechanism.

Do not design automatic account rotation as a response to enforcement.

## Choose the right interface for the workload

| Workload                                   | Recommended approach                                           |
| ------------------------------------------ | -------------------------------------------------------------- |
| Personal bot responding to its owner       | Keep it reactive and low-volume                                |
| User-initiated support bot                 | Reply to inbound conversations and enforce opt-outs            |
| Transactional business notifications       | Prefer the official WhatsApp Business Platform                 |
| Marketing to users who explicitly opted in | Use the official WhatsApp Business Platform and its policies   |
| Cold outreach to unrelated phone numbers   | Do not automate it                                             |
| Scraped or purchased contact lists         | Do not use them                                                |
| Mass group invitations                     | Do not automate them                                           |
| High-volume outbound campaigns             | Use an officially supported product designed for that workload |

## What `whatsapp-rust` does and does not provide

`whatsapp-rust` implements the WhatsApp Web protocol and provides the primitives needed to build applications on top of it.

It can provide protocol-level behavior such as:

* message sending and receiving;
* acknowledgements and receipts;
* presence and chat state;
* session management;
* protocol error handling;
* reconnect behavior;
* retry and resend handling.

It does not know:

* whether the recipient consented;
* why your application is contacting someone;
* whether a campaign is appropriate;
* whether a number came from a scraped list;
* what outbound volume is reasonable for your product.

Those are application-level responsibilities.

## What this project should not promise

Documentation, examples, integrations, and downstream projects should avoid claims such as:

> This configuration prevents bans.

> Use these delays to look human.

> Residential proxies make accounts safe.

> Warm the number for seven days.

> Keep reports below X%.

> Randomize messages so WhatsApp cannot detect automation.

None of these is a stable protocol contract.

A more accurate statement is:

> `whatsapp-rust` implements protocol behavior. Account policy, consent, message volume, recipient expectations, and application-level automation remain the responsibility of the application using it.

## Practical checklist

Before enabling outbound automation, verify that:

* [ ] recipients expect the messages;
* [ ] consent is persisted where applicable;
* [ ] opt-outs are persisted and checked before sending;
* [ ] scraped or purchased contact lists are not used;
* [ ] outbound traffic passes through bounded admission control;
* [ ] new-recipient fan-out is measurable;
* [ ] message handlers are idempotent;
* [ ] retries have a hard upper bound;
* [ ] explicit restrictions are not blindly retried;
* [ ] rate limits reduce upstream traffic;
* [ ] duplicate sends are detectable;
* [ ] a failure spike can pause outbound traffic;
* [ ] logs retain enough context to diagnose NACKs and rate limits;
* [ ] typing and presence are used for product behavior, not detection evasion;
* [ ] operators can disable outbound traffic without destroying the session.

If several of these controls are missing, fix the application before increasing outbound volume.