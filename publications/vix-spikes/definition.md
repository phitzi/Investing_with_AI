# Written definition: VIX spikes and SPY forward returns

This is the written definition I gave a brand-new Claude Code session, together with the daily VIX and SPY price files, so that it could rebuild the result independently. It deliberately contains no results. It comes from my Medium article "What Does SPY Do After a VIX Spike?".

1. Trading days. The trading days are the dates in spy.csv. From the first SPY date onwards, remove VIX rows on other dates (holidays). VIX rows before the first SPY date are kept only as history for definition 3. Spikes are counted only from the first SPY date. A one-day change is measured from the previous remaining day.
2. Spike, definition 1. The VIX close is strictly above 30. Exactly 30.00 does not count.
3. Spike, definition 2. The VIX close is at least 20% above the previous close. Exactly 20% counts.
4. Spike, definition 3. No more than 5% of all VIX closes from the first VIX date through that day, including that day, are at or above that day's close. Exactly 5% counts. At least two years of history are needed first.
5. Clusters. Built separately for each definition. A spike 20 or fewer trading days after the previous spike joins its cluster; 21 or more starts a new one. The gap is measured from the previous spike, not from the cluster's first day.
6. First day. The earliest spike in the cluster.
7. Entry and returns. Enter at the SPY adjusted close one trading day after the first day (day t+1). The h-day return is the close at day t+1+h divided by the close at day t+1, minus 1, for h = 5, 20 and 60.
8. Too close to the end. If the exit day is after the last date in the data, the return is left out of that horizon.
