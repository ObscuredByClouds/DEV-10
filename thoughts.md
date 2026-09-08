1) What will happen when we have two sequential move_selection on base_version=10 sent to IR but not yet responded? In case you proposed, there will be first update, that update some X and Y positions and its revision to 11, and then second move arrive, see that parameters already 11 revision and state conflict happen. This is ok? Why not apply? Maybe it is possible to perform less strict second-layer ordering for commands? Even if base version equal, and revision of parameter less than base_version in Command, can we still apply command and update revision to 12?
2) I don't think it is reasonable to generate UUID on frontend - this is responsibility duplication. And there can't be optimistic block addition - we still draw some placeholder, since even the icon is derieved from IR logic. Some placeholder with spinner until event arrived - i guess it is ok. Maybe in future we will push user experience to the limits, but first we need basic structure working.
3) Why system_id needed in add_connection command? IR knows all the ports, so it can add connection. We need to filter obly events, related to currently opened system, that's true. But can we just keep it inside IR state? Not to send every time. Or it is still better to include in commands, in your opinion?
4) From your words it seems like you propose two similar commands:
**enter_system**:

```
{
   system_id: "c14",
}
```

**get_snapshot**:

```
{
   system_id: "c14",
}
```
that both can lead to \[shapshot\]. Can we just use single one? And why do we need to send snapshot_required event if requested version is too old to delta recovery? Can't we just send full snapshot instead, skipping unnecessary step?
5) Hash - good. I'll remove it due fragile redundant check.