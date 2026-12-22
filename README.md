# MotiveWave Risk Trader

**English** | [Srpski](README.sr.md)

A manual-entry MotiveWave strategy that calculates order size from a predefined
stop-loss price and a percentage of the account value.

This repository contains the public releases and user documentation for Risk Trader.

[![Donate via Wise](https://img.shields.io/badge/Donate%20via%20Wise-9FE870?style=for-the-badge&logo=wise&logoColor=163300)](https://wise.com/pay/me/vladimirm323)

If Risk Trader is useful to you, you can voluntarily support its continued development.

When donating via Wise, please enter **Risk Trader** as your payment reference.

## Download

**[Download latest JAR](https://github.com/VladCyber/MotiveWave-Risk-Trader-Downloads/releases/latest/download/motivewave-risk-trader.jar)**

[GitHub Releases](https://github.com/VladCyber/MotiveWave-Risk-Trader-Downloads/releases/latest)

Tested on **MotiveWave 7.1.7 (build 651)**.
The compiled JAR is ready to use without building the source or installing the SDK.

![Risk Trader in MotiveWave with a simulated short limit entry, protective stop, risk/reward target and strategy panel](docs/images/risk-trader-motivewave.png)

*Risk Trader on a MotiveWave chart showing a simulated short entry plan, calculated position size, stop and risk/reward target.*

## Installation

### Installation from MotiveWave

1. Download `motivewave-risk-trader.jar` using the link above.
2. In MotiveWave, open a chart, go to **Study > All Studies**, and choose **Import**.
3. Select the downloaded JAR and complete the import. Restart MotiveWave.
4. Add **Risk Trading > Risk Trader** from the studies/strategies menu, or search for `Risk Trader`. Configure it and show its strategy panel.
5. Select a **Simulated** or **Replay** account for the initial check. Set the entry type, stop price, risk and target before activating. The default **Auto Rotation** mode requires Zone Rotation Detector on the same chart and a daily goal. For standalone use, select **Risk/Reward** as the target mode.

[MotiveWave – Add a Custom Study](https://docs.motivewave.com/knowledge-base/study/add-a-custom-study)

### Manual installation and updates

1. Download the latest JAR and fully exit MotiveWave.
2. Open the `MotiveWave Extensions` folder in your home directory.

   | OS | Default path |
   | --- | --- |
   | macOS | `~/MotiveWave Extensions/` |
   | Windows | `C:\Users\<username>\MotiveWave Extensions\` |
   | Linux | `~/MotiveWave Extensions/` |

3. If Risk Trader is already installed, back up its previous JAR outside this folder and replace it with the new `motivewave-risk-trader.jar`.
4. Restart MotiveWave. Existing charts will load the updated strategy.

For a custom extensions directory, check `SDK Ext Folder` in the MotiveWave advanced settings.

[MotiveWave SDK Programming Guide – Deployment](https://motivewave.com/sdk/MotiveWave_SDK_Programming_Guide.pdf#page=62)

## Risk Trader alongside the chart

On the floating Risk Trader panel, click the platform's native icon to return it
to the dock. The dock displays Market/Limit, stop, risk and risk presets,
contract limit, and target. Only the fields relevant to the selected entry and
target types are displayed. The account selector is next to the instrument
label. The order plan and action buttons are at the bottom. When selected,
Risk Trader fills the entire height of the right-hand column next to the chart.
Additional options, such as commission, are available in the study settings.

### Keyboard shortcuts

Shortcuts work on the selected chart with the Risk Trader panel visible.
Selecting the chart or its page is sufficient to enable the shortcuts. A regular
left click on the chart or the panel also sets the focus. Use the keys without
modifiers and outside input fields, drop-down lists, and menus. Order actions
require an active strategy. Selecting another chart or view clears the previous
shortcut context.

| Key | Function |
| --- | --- |
| **A** | **Activate** activates Risk Trader on the selected account |
| **L** | Selects **Limit** entry mode |
| **M** | Selects **Market** entry mode |
| **Enter** | Submits an entry or adds contracts in the displayed **Limit** or **Market** mode |
| **Space** | **Break even** |
| **C** | **Cancel entries** |
| **F** | **Close Now** closes the position of this Risk Trader instance and deactivates it. If the position is flat, it cancels that instance's working entry orders. |
| **R** | Increases Risk/Reward by 1 |
| **E** | Decreases Risk/Reward by 1 |

**R** and **E** work in **Risk/Reward** mode when the full increment or decrement
fits within the range of 0.01 to 100. The unmodified **R** key is reserved in
the Risk Trader window even when the panel is temporarily hidden. In an input
field, **R** continues to function as a typing key.

Risk Trader reserves the unmodified **F** key in the window where it is loaded.
It closes only the selected instance's position. In the MotiveWave keyboard
settings, remove the unmodified **F** shortcut from **Flatten All** so that **F**
remains reserved for Risk Trader even when switching to another window.

**Enter** submits an order in the context of the selected Risk Trader chart
using the displayed entry mode. No order is submitted if the selected chart, entry mode, strategy context,
position direction, or focus changes during the keystroke. Press **Enter** again when the view and focus are correct.

## Order previews and Risk/Reward

- The Risk Trader panel displays the direction, quantity for the next entry,
  and estimated risk. If an entry is unavailable, the reason is displayed in
  the panel. The stop and limit labels display the quantity alongside the price.
  The RR target label displays the ratio and price, for example
  **RR2 TARGET 7394.75**. MotiveWave displays the working target quantity on its
  own order label. The order plan is recalculated while dragging, and the new
  price is saved when you release the line.
- While a position is open, the purple and turquoise dotted lines show the
  estimated combined stop and target after the next addition. These projections
  use the locked initial risk budget and are displayed when there are no other
  working entry orders. The actual stop and target are recalculated using
  confirmed fills. Configure this display in `Display > Order preview lines`.
- For **Risk/Reward (RR)**, disable the rotation target in the `Target` group,
  turn on `Enable target`, and select `Risk/Reward (RR)`. A value of 2 targets
  a net profit of twice the risk to the stop, taking the estimated commission
  into account. After adding to the position, the combined risk is calculated.
  Break even retains the reference stop for RR. While the strategy is active,
  you can drag the RR target on the chart both before and after the entry fills.
  The line displays the new RR while dragging. Releasing it saves the ratio
  and updates the working target. An enabled daily limit caps the new price.
  If you drag the label of the actual target order in MotiveWave, the new price
  is converted to RR relative to the average entry price and reference stop.
  **R** and **E** remain available. When `Respect daily goal` is enabled, the
  maximum RR corresponds to the furthest tick that fits within the remaining
  daily goal after commission. The panel, chart label, shortcuts, input, and
  dragging all use this limit.
- In **Price** mode, the target line can be dragged before entry. When a position
  exists, make manual changes using the actual target order in MotiveWave.
  `Cancel Entries` in the strategy menu requests cancellation of working entry
  orders belonging to Risk Trader only. Closing through the protective stop or
  target also requests cancellation of any remaining working add-on orders.

## Compatibility with MotiveWave 7.1.7

Verified on an installation of **MotiveWave 7.1.7, build 651 (December 12, 2026)**.
[Official release](https://support.motivewave.com/download.htm).
The development SDK from the official archive has been updated to the
December 10, 2026 release.

Risk Trader uses the platform's native strategy panel and controls, which follow
the new interface. Configure line styles under `Display > Order preview lines`.
Existing colors and styles are preserved. The `STOP`, `LIMIT`, and target labels
now use the active chart's font, text color, and background, including theme or
font size changes without having to add the strategy again. The label border
retains the color of its corresponding line. The price in the label follows
the line as you drag it.

Risk Trader determines the direction automatically. The stop price label
shows `LONG STOP` or `SHORT STOP` as soon as the prices are sufficiently far
apart. The dock adapter verifies that the panel is associated with the correct
strategy instance and retains the native account and order controls.

The internal integrations with Rotation Detector and the selected account's
`Balance` and realized `Session P/L` have been verified. Account data retrieval
rejects static or global sources and ambiguous account selections.

Verification includes the existing risk calculations, simulated order lifecycle,
and native label rendering in both light and dark themes. The tests run without
connecting to a broker or submitting real orders. After replacing the JAR,
restart MotiveWave so that the existing instances and native panel load the new
code.

## Current workflow

1. Add the `Risk Trading > Risk Trader` strategy to the chart.
2. Select Market or Limit. The trade direction is determined automatically.
3. For Limit, enter the entry price. For Market, quantity is estimated using the
   Ask for Long and the Bid for Short, based on an executable quote for the
   trading instrument.
4. **Enter the stop price first.**
5. `Use opposite rotation boundary as target` is enabled by default. The strategy
   automatically finds the confirmed boundaries of the `Zone Rotation Detector`
   on the same chart. The stop's position relative to the entry price determines
   direction. A stop below entry means Long, and a stop above entry means Short.
   Enter a value in the existing `Max daily profit (account currency)` setting.
   The rotation target always uses this daily limit. Disabling the rotation
   target makes the previous `Enable target`, price and total trade profit
   options available.
6. Set the risk (1% by default) and the source of the account value.
7. Activate the strategy and press `Enter Now`.
8. The strategy calculates the quantity and submits the entry order. It submits
   the protective GTC stop and, if enabled, the GTC target only after the entry fills.
9. Additional entries in the same direction are allowed. After each fill the
   shared protective stop and target are adjusted to the total position. In
   `Trade profit` mode, the target price is automatically recalculated to keep
   the total net profit of the position at the specified amount, taking the
   configured commission into account.
10. The stop and target behave as OCO orders. Once either one fills completely,
    the strategy cancels the other. After a partial fill, both orders are adjusted
    to the remaining position.

Before confirming an entry, the chart displays interactive lines for the stop
and limit entry prices. The limit line is visible only when `Limit` is selected
and disappears when `Market` is selected. Drag the blue/red handle with the
mouse to adjust the price. Releasing the mouse saves the new price to the
settings for the next time you press `Enter Now`.
The target line appears when `Enable target` is selected and a valid target
price or profit amount is entered. For profit, RR or rotation targets, the
active strategy shows an estimate before entry whenever the plan is valid.
After the fill, it uses the confirmed price and quantity.
The initial stop and limit lines are placed at the current price. Separate them
and set them in a valid relationship before submitting an order. You can also
switch entry modes from the strategy's context menu using `Use Market Entry`
or `Use Limit Entry`.

You can switch between Market and Limit while a position is open, without
deactivating the strategy. The change applies to the next entry. Select
`Use Market Entry` or `Use Limit Entry` from the context menu. For Limit, set
the blue line or price, then press `Enter Now` or select
`Add to Position (Market/Limit)` from the same menu. The limit line immediately
appears or disappears, and the selected entry type is retained when studies
are reloaded. Additional entries follow the direction of the open position.
The limit price must remain above the stop for Long and below the stop for
Short. Existing working entry orders remain active at their original types
and prices. Changing the entry type alone does not submit new orders.

In the same context menu you can select `Entry / add risk 0.1%`,
`Entry / add risk 0.25%`, `Entry / add risk 0.5%` or `Entry / add risk 1%`.
The currently selected percentage is marked and corresponds to the
`Entry / add risk (% of account)` setting. It determines the size of the
next entry or addition based on the current balance and specified stop.
Changing the percentage alone does not submit an order or change the stop
or target.

Under `Risk Order > Risk sizing` or in Quick Settings, configure
`Max engaged contracts (0 = no limit)`. For example, a maximum of 10 with
4 open contracts allows up to 6 more. If 2 contracts are already committed to
working entry orders, a new entry can add up to 4. Risk Trader first calculates
the size from the risk percentage and then reduces it to fit the available
capacity, respecting `Quantity step`. The calculated size is never increased.
When no capacity is available, entry and `Add to Position` are blocked.
The menu displays the maximum and the number of currently engaged contracts.

This limit covers the combined open position and remaining working Risk Trader
entry orders within the context of that strategy, its instrument and its
selected account. Contracts traded earlier in the session and contracts from
other instruments or strategies are excluded. Closing part or all of the
position frees capacity. A value of 0 disables the limit, and the setting is
saved separately for each chart. If the limit is lowered below the combined
position and working entries, the strategy requests cancellation of the
working entries. It leaves the existing position, stop and target in place.
Further additions are blocked until capacity becomes available. An order that
fills before cancellation is confirmed can still increase the position.

When the first entry is submitted, the strategy records the initial risk
percentage and its monetary amount in the account currency. This amount
remains the risk cap for the shared stop throughout the trade. For example,
an initial entry at 1% on a 50,000 account locks in a risk cap of 500.
After selecting 0.5%, the additional entry is sized separately at 0.5%, while
the stop for the total position continues to use the original cap of 500,
including the configured commission. A higher percentage for additional
entries also leaves the original cap unchanged. If the commission for the
total position and working entry orders would consume the cap, the addition
is rejected. After a fill, the stop moves closer to the average entry price
as needed. The initial percentage and amount are shown in the menu as
`Trade stop risk cap`.

The cap is saved in the strategy's settings separately from those copied to
other charts. It persists across balance changes, changes to the risk
percentage for additional entries and reloads. Once there is no open
position or working entry order, the cap is released and a new trade locks
in its own initial cap. If a position was opened by an older version that
did not record the initial cap, further additions are blocked until that
trade ends. Load the new behavior for the first time while flat.

Under `Risk Order > Daily profit target — selected account`, enter
`Max daily profit (account currency)` and enable
`Enable max daily profit target`. The option is disabled by default and
requires a positive amount. The context menu also offers a
`Use Max Daily Profit Target` toggle and displays the daily goal, the reported
`Account realized Session P/L` and the amount of `Remaining daily profit`.

The daily target uses the realized `Session P/L` of the exact account to which
the Risk Trader order belongs, including trades in other instruments or
outside the strategy. Goal calculations are separate for simulated and live
accounts. Hover over the `Daily goal` field to see the account name, its
realized session P/L and the remaining amount toward the goal. The currency
and session reset follow the selected account.
The following description of the daily-profit-only target applies when the
rotation and RR targets are disabled. Daily target mode then takes precedence
over a fixed price or trade profit target and automatically submits a target
after a fill. The target for the total open position uses only the remaining
profit toward the daily goal, calculated as
`max daily profit − realized Session P/L`. If the goal is 1,000, the first trade
with no prior profit targets 1,000. After realizing 300, the next trade targets
700, and after realizing a total of 750, it targets 250. A daily loss of 200
means a further 1,200 is required to reach the 1,000 goal.

The target price is adjusted for the average entry price, total quantity,
configured commission and tick size. It is recalculated after an addition,
a partial close or a new realized profit reported by the account. The strategy
leaves an unchanged target in place between updates. The chart shows a
`DAILY TARGET` line. The locked initial stop risk remains independent
of the daily profit. The broker must report the updated `Session P/L` first.
Tick rounding, actual execution and commission can produce a result that
differs slightly from the goal.

When realized profit reaches or exceeds the limit, Risk Trader blocks new
entries and additions and cancels its working entry orders. If a position is
still open, the remaining profit is zero. Its target is set at a price that
covers the remaining position and configured commission, rounded to the
more favorable tick. The stop remains active. The strategy checks this at
activation, on bar updates, after fills and before every new entry. Filled
orders are unaffected. Entry restrictions follow the current `Session P/L`.
When it drops below the limit, including an account reset for a new session,
entries are allowed again. If other trades subsequently reduce realized
profit, trading can resume before the end of the day.

If the limit lacks a valid amount or `Session P/L` is unavailable, new
entries are blocked. Working Risk Trader entries for an identified account
are cancelled. The last valid target is retained until recalculation becomes
possible, and the stop remains active. Manual entries and other strategies
are unaffected by this option. Daily limit settings are separate for each
chart because charts may use different accounts. After updating MotiveWave,
check the reported `Session P/L` before using the limit.

The `Position management` group contains a one-time control,
`Move stop to break even (click)`. If there is an open position and an active
protective stop for the strategy, clicking this control moves that stop to
the average entry price. If either the position or stop is missing, the
strategy displays a warning. Break-even mode adjusts to the new average
entry price after an additional fill.
The break-even state is saved for the specific trade, account and instrument,
together with the identity of the Risk Trader protective order. Reactivating
the strategy restores the state when the platform restores the corresponding
open position and protective stop. If the stop is not yet available,
additions remain blocked until it is confirmed and the existing target
price is retained. After confirmation, the RR target continues to use the
trade's reference risk. Closing the trade clears the state and the next
trade starts with the standard stop calculation.
A Replay account may retain its execution history after a platform restart,
although testing on MotiveWave 7.1.7 found that open Replay positions and
orders were not restored. Strategy recovery with preserved orders is also
covered by simulated tests.

A stop below the reference price indicates Long, and a stop above it indicates
Short. For Limit, the reference is the configured Limit price. For Market, it is
the midpoint of a valid Bid/Ask spread. If a complete spread is unavailable,
the plan uses the last available price to determine direction. Even in this
case, Market entry requires a valid executable quote on the selected side.
When the stop and reference price are equal, no valid entry exists.
Additional entries follow the direction of the open position and require the
stop to remain on the protective side.

If Risk Trader is added to several active charts for the same futures contract,
changes to trading settings on one chart are copied to the other charts for
that contract. The balance source and manually entered balance remain separate
for each chart because charts may use different accounts. The daily profit
target and maximum number of engaged contracts are also stored separately
for each chart. The `Move stop to break even (click)` control applies only to the
chart where it is used, as it represents a one-time action.

The `Active account Balance` option uses the changing `Balance` value in the
MotiveWave Account tab for the account selected on that chart. At activation,
the strategy logs the observed Balance and corresponding risk cap. Before
each new entry, it reads the Balance again. A new order requires a successful
Balance read. Since the MotiveWave SDK does not expose this field directly,
the strategy accesses the current application version's internal account
object. Check the activation log after updating MotiveWave. To use a fixed
basis, select `Manual account value` and enter the desired amount.
The risk amount is an upper limit. The quantity of whole contracts is rounded
down, so the estimated risk at the specified stop may be less than the cap.
After execution the stop moves closer to entry as needed to keep total risk
within the limit, respecting the specified stop and rounding to the tick size.

Market entry and additions require a finite, positive, executable quote for
the actual trading instrument, using `getBuyPrice()` for Long and
`getSellPrice()` for Short. On a cross-trade chart, this could be MES even
when the ES chart already has historical candles. Without such a quote, the
entry is rejected with a message identifying the instrument and quote side.
Entry is also rejected when the stop is no longer on the correct side of the
executable price. The executable price is used for quantity and target
preview calculations.

This check prevents a reproduced zero-price fill on the MotiveWave
`simulated` account when `Fill Immediate` is enabled and no valid Bid/Ask
is available. Market entries require an executable quote even when historical
candles are present. Limit orders can still be placed as working orders
without a quote. Existing protective orders and their cancellation are
independent of this check.

## Testing and updates

Risk Trader is distributed as an obfuscated JAR targeting Java 21. Compatibility
is checked against the installed MotiveWave runtime and its bundled Java. The
compiled JAR manifest records the platform version, build and both SDK checksums.

The validation suite checks risk calculations, simulated order handling, chart
isolation, strategy panel behavior and price-label rendering in light and dark
themes. The tests run without connecting to a broker or submitting live orders.

Download new versions from [GitHub Releases](https://github.com/VladCyber/MotiveWave-Risk-Trader-Downloads/releases/latest)
and follow the [installation instructions](#installation). Restart MotiveWave
when updating the strategy. MotiveWave 7.1.5 can retain the previous native panel
bindings when using `Auto Load Studies`, so the buttons may only reflect the
updated strategy after a restart. Risk Trader prepares its lines and listeners
when reloading, and repeated calculations preserve the saved trade risk and target.

## Rotation target (default mode, automatic connection)

`Use opposite rotation boundary as target` under `Risk Order > Rotation target` is enabled by default. The strategy automatically reads the confirmed full boundaries from one `Zone Rotation Detector` on the same chart. There is no low/high input selection. Previously saved Open/High/Low values are ignored. Direction is still determined by the stop price relative to the entry price. Keep Risk Trader and your Zone Rotation Detector up to date, and restart MotiveWave after updating either extension. Use one Rotation Detector per chart. Two detectors make the source ambiguous and block new entries.

The automatic connection uses a read-only adapter for the native PricePlot/DataContext/DataInput objects of the installed MotiveWave version. The selected inputs must belong to the same chart, the exact `local.rotation/ZONE_ROTATION_V1` study and the same detector instance. New entries are blocked on unsupported versions or when a complete pair of confirmed boundaries is unavailable. After updating the platform, check the log when activating the strategy. `automatically connected to Rotation Detector on this chart` confirms that the source was found, while rotation activity is checked when entering a trade. The test checks the installed runtime API signatures, chart isolation and source pairing.

For a Long position, the target is the upper full boundary. For a Short position, it is the lower full boundary. When the first entry order is submitted, the strategy saves the boundary price and direction. After the fill, it automatically submits the target for the entire position. The target net profit is **the lower of the profit at the opposite boundary and the remaining daily profit** (`Max daily profit − account realized Session P/L`). If the full boundary is closer, the target remains at that boundary instead of extending to the daily maximum. For example, if the limit is 1,000 and realized profit is 700, a boundary yielding 200 keeps the target profit at 200. If the boundary yields 500, the target is moved closer to the entry to aim for a maximum profit of 300. The daily limit applies in this mode even when the separate `Enable max daily profit target` option is disabled.

The strategy calculates total quantity, average price, the monetary value of the price movement and the configured round-trip commission. It rounds toward the entry to keep the planned net profit within the remaining limit. Position additions, partial exits and changes in Session P/L trigger recalculation of the daily limit. The boundary captured at the start of the trade remains fixed even after the rotation ends or changes. When there is no position or entry order, the boundary is cleared for the next trade. The saved boundary is restored on reload and remains specific to each chart. For existing open positions without a saved boundary, the existing target is retained and position additions are blocked until the position is flat.

A new entry requires a valid daily limit, an available Session P/L value and a confirmed rotation. The strategy reads only the most recently completed bar and disregards earlier rotations. Data older than 30 minutes is rejected. If no profitable tick exists within both limits, new entries and position additions are rejected. If the position is already open and other trades reach the daily limit, the remaining target may yield zero or slightly negative net profit due to tick size or commission. The strategy does not round the target further away to create additional profit. If P/L data becomes unavailable, the last valid target and protective stop are retained. The limit determines the order price. Actual daily realized profit may differ due to broker updates, actual fills, other trades and actual commissions.

The compatibility tests use the installed MotiveWave SDK/runtime and fully simulated orders, without connecting to a trading account or submitting live orders.

### Manually adjusting a submitted target order

Once the first automatic target has been submitted, you can drag the actual `RISK_TRADER_TARGET` limit order on the chart or DOM. In Risk/Reward mode, the new price is saved as the RR ratio. In other modes, the strategy saves the adjusted price for that trade and displays the `MANUAL TARGET` label. In rotation mode, you can move the order closer to or further away from the original full boundary.

The daily profit limit still applies. If the manually selected price would yield more net profit than the remaining daily limit, the strategy moves the actual target closer to the entry on the next update. The desired manual price is retained. As the remaining daily profit increases, the target may return as far as that price. Quantity and the daily limit are adjusted after position additions and partial exits. The remaining P/L depends on the data already reported by the broker.

The manually selected price and the last price set by the strategy are stored separately for each trade and chart. Adjustments made by the strategy to enforce the limit leave the saved manual price intact. The previous price while a broker order modification is pending is also excluded from manual changes. Reloading restores the manually selected price. When there is no position or entry order, the manual adjustment is cleared and the next trade again uses the initial rotation target. An existing target without a recorded last automatic price is adopted as the manually selected price. This feature requires the manually adjusted order to retain the `RISK_TRADER_TARGET` identifier.

## Safety limitations v1

- Initially use only a Simulated/Replay account.
- Market order sizing uses the executable quote before the fill. Slippage can increase actual risk.
- Partial fills and additional fills immediately update the quantity and price of the shared protective stop.
- Entries in the opposite direction are blocked while this strategy has an open position or an active entry order.
- Standalone manual stop orders remain untouched. The strategy manages only orders with its `RISK_TRADER_STOP` identifier.
- Availability of Balance data and supported order types depends on the broker.
