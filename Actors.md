**Actors** are mod entities that are used for playing back player recorded actions (**player recordings**). Their outer look can be customized using **custom models**, and they can be attached to **director block**.

For more information, see sections about **[player recording](./Player-Recording)**, **[custom models](./Custom-Models)** and **[director blocks](./Director-Block)**.

## Ghost actors

In other sections of this Wiki, you've probably seen a term *ghost actors*. This section of the document is here to clarify who are *ghost actors*.

*Ghost actors* are actors which are being spawned only for a small span of time. They're spawned only for playback of given **player recording**, and then when playback is over, they're disappear.

Example of a *ghost actor* is an actor that spawned with `/action play` **command** or an actor that spawned from **director block** which doesn't have attached actor (meaning a *ghost actor*).

For more information, see sections about **[commands](./Commands)** and **[director block](./Director-Block)**.

## Using actors

Most of the workflow related to actors is described in the section about **[items](./Items)**.