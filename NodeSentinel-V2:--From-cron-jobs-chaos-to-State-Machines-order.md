Our vision is to create the ultimate monitoring tool, focused entirely on the needs of operators.

Our v1 focused on simplicity: by providing a ready-to-start Telegram bot, zero-configuration needed, to emit alerts for when things go wrong, and a dashboard with the most important stats. For Our v2, that's just the beginning. We're building a combination between an advanced dashboard and an operator-focused explorer where you can track every important event: deposits, consolidations, missed attestations, proposed blocks, detailed reward breakdowns, etc. For those who need to integrate this data into their own systems, we're also developing a full-featured API. And to ensure alerts reach you wherever you are, we're adding more integrations like Discord and email.

### Lessons from Our First Version

Our first version taught us a valuable lesson. We used a collection of independent services and cron jobs, but in practice, it was chaos. Debugging was a nightmare, the flow of data was hard to trace, and adding new features was risky.

Our solution was to **re-architect our entire indexer around a powerful paradigm that mirrors the Beacon Chain itself: state machines.** We've built our entire stack using **TypeScript**, making the project accessible to a vast community of developers.

---

## The Architecture: A Workflow Modeled as a State Machine

The high data volume from chains like **Ethereum Mainnet** and **Gnosis Chain** requires extreme organization and optimization. Our state machine architecture is designed specifically to manage this complexity. Instead of isolated jobs, we now have a hierarchical system where the entire workflow is modeled as a series of nested state machines, making the entire system easier to reason about.

Here’s a more detailed look at how it works:

### 1. Proactive Epoch Creation

The process starts with a simple, resilient component that runs ahead of the chain. Its only job is to ensure that records for future epochs are always pre-populated in our database model. This prevents the system from ever having to wait and ensures there's always a pipeline of work ready to be processed.

### 2. High-Level Epoch Orchestration

A master **Epoch Orchestrator** machine acts as the project manager. It is designed to work on multiple epochs simultaneously. It typically keeps two **Epoch Processors** running in parallel: one for the current epoch being actively indexed, and one for the next epoch. This allows the system to perform time-consuming work in advance.

### 3. Parallel Epoch-Level Processing

This is where the orchestration logic shines. The processor for the next epoch focuses on fetching data that can be known ahead of time, like validator committees and proposer duties. Fetching committees is particularly resource-intensive, so starting this early is a critical optimization.

Meanwhile, the processor for the current epoch is handling its own set of tasks, such as fetching validator balances and waiting for its slots to finish processing so it can calculate final rewards. The result is that when the current epoch finishes, the next epoch is ready to begin, creating a high-speed, continuous indexing flow.

### 4. Sequential Slot Orchestration

After an epoch's initial data is ready, a **Slot Orchestrator** machine takes over. It ensures all slots within that epoch are processed one by one, in perfect order. It launches a worker for the first slot, waits for it to complete, and only then moves to the next.

### 5. Parallel Slot-Level Processing

The **Slot Processor** is the workhorse. Upon starting, it runs initial checks:

- Is the slot ready?  
- If the slot was missed, it moves on.  
- If a block exists, the machine processes all its contents in parallel:  
  - attestations  
  - deposits (both consensus and execution)  
  - voluntary_exits  
  - withdrawals  
  - consolidations  
  - proposer_slashings  
  - attester_slashings  
  - multiple reward types (block, sync, and execution layer)

## From Raw Data to a Space-Efficient Storage Strategy

Our entire data strategy is designed for efficiency, allowing the indexer to run on lightweight servers. We use two formats for hourly data:

1. **Aggregated Stats**  
   An hourly table holds summarized numeric stats, like total rewards or missed attestation counts — perfect for powering fast dashboard queries.

2. **Compact Historical Logs**  
   Another hourly table stores granular event data. To keep this extremely space-efficient, we don't store large JSON objects. Instead, we store data points in a compact, ordered string.

An operator can define a threshold for how much granular history to keep. Once data ages past this threshold, our system automatically prunes it, ensuring the database remains lean and cost-effective.

## A More Predictable Future

Adopting a state machine architecture has transformed our project, providing the robust foundation needed for our vision. It gives us a clear, visual flow of data that makes the system easier to understand, debug, and extend. We believe this pattern is a powerful model for complex data processing, and we’re sharing it because we believe in the power of open source.

We invite you to see what we're building:

- **Try the tool:** <a href="https://node-sentinel.xyz" target="_blank">node-sentinel.xyz</a> — monitor your validators and get instant alerts.  
- **See the code:** our <a href="#" target="_blank">open-source repository</a> — we’d love your feedback and contributions.  
- **Explore the architecture:** check our <a href="https://stately.ai/registry/editor/62068dfa-b0d5-42fc-8cfb-03389c33d4f6?machineId=1b02c5cf-605d-4ea6-afdf-3b173b4c0079&mode=design" target="_blank">visual state machine models</a>.  
- **Preview what’s next:** the <a href="https://v2-node-sentinel.vercel.app/" target="_blank">v2 explorer</a> — our new UI in development. 

We welcome any feedback, ideas, or contributions from the community.
