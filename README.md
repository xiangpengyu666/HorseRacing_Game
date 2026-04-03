# SPEC.md — Horse Racing Party Betting Game

**Project Name:** Horse Racing Party Betting Game  
**Product Manager:** Xiangpeng
**Developer:** Josh
**Project Type:** Browser-based multiplayer party game  
**Target Platform:** Pure front-end browser  


---

## 1. Project Overview

### 1.1 Project Goal

Create a browser-based horse racing party game **suitable for offline events / Demo Day showcases**:

- 4 racers each participate in the race using their own computers
- Spectators watch and place bets on the champion
- The pace of the game is clear, highly watchable, and easy to understand quickly
- The overall style is funny and dramatic, making it suitable for attracting a crowd on-site

### 1.2 Product Positioning

This is **not** a realistic horse racing simulator, but rather a party game that emphasizes the following characteristics:

- On-site showcase / Live Demo experience
- Short match loops / Quick rounds
- Audience participation / Spectator betting and reactions
- Odds tension / Dynamic odds changes
- Chaotic random events / Slot-machine-driven dramatic events

### 1.3 Core Value

- 4 racers participate using different devices
- Spectators watch, bet, and observe
- Horses run automatically + players perform keyboard interactions at specific moments
- Two attributes: speed and luck
- A dramatic random event system driven by a slot machine
- Funny horse identities (such as "Tax Evasion Jr." and "USB Dongle")
- Strong shared big-screen watchability

---

## 2. Core Experience

### 2.1 Racer Experience

Each of the 4 racers, on their own computers:

- Sees the track view of **only their own horse**
- Can see a progress bar containing everyone's progress and the current ranking
- After the 3-2-1 countdown ends, performs **keyboard input** to gain a speed boost
- Sees their own event feedback (slot machine results, event text, visual effects)
- Sees whether they won the championship after the race ends

**Low physical burden**: Horses run automatically, so players do not need to mash keys the whole time and only interact at specific moments.

### 2.2 Spectator Experience

Spectators, on the **main screen**:

- See **split-screen views of 4 tracks** (2×2 layout), with each track corresponding to one racer
- See the real-time progress of the 4 horses and ranking changes
- Watch slot machine events trigger and dramatic race reversals
- Choose whom to bet on and view real-time odds before the race
- View their payout results after the race ends

**Overall experience**: A combination of a party game + horse racing show + spectator betting activity.

### 2.3 Host Experience

The host controls the pace of the match:

- Open/close the betting phase
- Start the race
- Control the next round / reset

---

## 3. Participation and Chip Rules

### 3.1 Becoming a Racer

To become a racer, a player must pay **1 GIX Buck**.

### 3.2 Participating in Betting

To participate in betting (as a spectator), a player must pay **1 GIX Buck**.

### 3.3 Chip Rules

**1 GIX Buck = 10 chips**

Betting during the match uses chips.

### 3.4 Betting Method (Revised)

- The **bet amount is flexible**; it is not restricted to 1 GIX Buck
- As long as a player has chips, they can freely bet any amount
- 1 GIX Buck can be exchanged for 10 chips, and purchases are unlimited

### 3.5 Multiple Uses of Chips

Chips serve as:
- The in-game betting medium
- A consumable resource at the event site
- Something that can be used to redeem project merchandise (such as exquisite little horse souvenir stamps)

---

## 4. Player Roles

### 4.1 Racers (Fixed at 4 People)

- Each racer participates using their own computer/device
- Each racer controls one horse (randomly generated)
- Each racer uses the keyboard to interact
- Pays a 1 GIX Buck entry fee

### 4.2 Spectators (Unlimited Number)

- Watch the race on the main screen
- Bet on the horse they think will win (pay 1 GIX Buck to get 10 chips)
- View odds, events, and results

### 4.3 Host (1 Person)

- Controls the pace of the match
- Opens/closes betting
- Starts the race
- Controls the next round / reset

---

## 5. Dual-Screen Architecture

### 5.1 Racer Screen (Player's Personal Computer)

**Layout**:
```
┌───────────────────────────────┐
│                               │
│      My Horse (Lane X)        │
│      [Track View]             │
│                               │
│   ┌─────────────────────────┐ │
│   │ Horse Name                   │
│   │ Progress Bar | Current Number│
│   └─────────────────────────┘ │
│                               │
│   [Slot Result Area and Interaction Prompt Area] │
│   [Event Text Area]           │
│                               │
│                               │
│                               │
└───────────────────────────────┘
```

**Displayed Content**:
- The track visual for the player's own horse (pixel style)
- The horse's stat card (name, description, speed, luck)
- Progress bar and current rank
- Slot machine results (three spinning symbols)
- Event text (such as "Jackpot Boost!")
- 3-2-1 countdown and key prompt (such as "Press SPACEBAR")

**Independence**:
- Racers will not see other players' horses
- Racers each use one computer to participate in the race
- All content is from that racer's own perspective

### 5.2 Main Screen (Big-Screen Viewing)

**Layout**:
```
┌─────────────────────────────────────────┐
│                                         │
│  Lane 1 (Player 1) │  Lane 2 (Player 2) │
│  [Track View]      │  [Track View]      │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│  Lane 3 (Player 3) │  Lane 4 (Player 4) │
│  [Track View]      │  [Track View]      │
│                                         │
└─────────────────────────────────────────┘
```

**Displayed Content**:
- A pure 2×2 split-screen composition
- Each split-screen shows the racer screen content of the corresponding lane

### 5.3 Betting and Result Interface

**Pre-race betting interface** (independent from the race screen):
- Spectators enter the betting interface before the race begins
- Choose the horse they want to bet on (4 horse cards available)
- Enter the number of chips to bet (flexible amount)
- Real-time display of odds (odds = total prize pool / total chips on that horse)
- Confirm or change the bet

**Post-race result interface**:
- Announce the champion
- Show the final ranking
- Show payout results
- Optional: display a countdown to the next round or go directly into the next betting interface

---

## 6. Core Game Flow

### 6.1 Lobby Phase

**Host actions**:
- Start a new race
- Trigger race initialization
- 4 horses are randomly generated and assigned to Lanes 1-4

**Everyone's screens**:
- Show the information card for the horse in each lane (name, description, speed, luck)
- The main screen shows the 4 tracks and the 4 horses in a stationary state

**Duration**: About 20 seconds for everyone to read the horse information

### 6.2 Betting Phase

**Spectator actions**:
- Choose a betting target (click on a horse)
- Enter the number of chips to bet
- See odds changes on the main screen: `Odds = Total Prize Pool / Total Chips on That Horse`
  - Fewer people betting on it → higher odds
  - More people betting on it → lower odds

**Before the race starts**:
- The host closes betting (no more bet changes allowed)
- Odds are frozen

**Duration**: About 30 seconds

### 6.3 Race Phase (Ideal 120 Seconds)

**Every 10-second cycle** (excluding countdown):

1. **Interaction phase (5 seconds)**
   - The racer screen shows a 3-2-1 countdown
   - After the countdown ends, the racer presses the prompted key to gain a speed boost
   - The main screen's four split screens synchronously show their respective 3-2-1 countdowns

2. **Event phase (about 5 seconds)**
   - Show a 5-4-3-2-1 countdown before the event is triggered
   - The slot machine starts spinning (displayed on the racer screen and the corresponding split screen on the main screen)
   - The slot machine settles on three symbols
   - An event is triggered based on the symbol combination:
     - Three identical → strong event
     - Two identical → weakened event
     - All three different → nothing happens (display "Safe round")
   - The event immediately affects the horse's position (slowdown, acceleration, stop, etc.)

**Horse behavior**:
- Under normal circumstances, horses automatically run forward (distance advanced per second is determined by speed)
- When interaction succeeds, that horse gains a speed boost (boost)
- When an event is triggered, the horse is affected (speed change, position change)
- The luck attribute affects event outcomes: lucky horses are more likely to receive beneficial events

**Ideal duration**: About 120 seconds, including 12 event trigger opportunities

### 6.4 Result Phase

**Race end condition**:
- The first horse to reach the finish line = champion determined; after the champion is determined, all horses will wait until everyone finishes the race

**Result announcement**:
- All racer screens display champion information
- All racer screens display the final ranking (1st/2nd/3rd/4th)
- The main screen displays the same result information

**Payout settlement**:
- If a horse wins, all spectators who bet on that horse receive:
  - `Winnings = Bet Chips × Odds`
- If they bet incorrectly, they lose the chips they bet
- The result screen shows the spectator's profit/loss

**Duration**: About 10-15 seconds, then the next round can begin

---

## 7. Horse System

### 7.1 Horse Generation

No AI is needed. Horse identities are randomly generated through a **locally hardcoded content pool**.

At the start of each new race, 4 different combinations are randomly drawn from the name pool and description pool and assigned to Lanes 1-4.

### 7.2 Attributes of Each Horse

| Attribute | Description | Range |
|------|------|------|
| **Lane Number** | Lane 1-4 | Fixed |
| **Random Funny Name** | Randomly drawn from the name pool | - |
| **Funny Description** | A short one-line description | - |
| **Speed** | Base running speed | 1-10 |
| **Luck** | Luck value in random events | 1-10 |
| **Color / Sprite Variant** | Distinguishable visual difference | 4 different types |

### 7.3 Speed

- **Definition**: The horse's base performance in automatic running under normal circumstances
- **Effect**: Horses with higher speed have stronger average forward movement
- **Calculation**: Distance advanced per second ∝ speed value
- **Does not decide everything**: Interaction and events can allow a slow horse to come back

### 7.4 Luck

- **Definition**: In random events, the horse is more likely to receive good results, or less likely to receive heavy penalties
- **Does not decide everything**: Luck should be reflected in appropriate situations; everything is for fun effects

### 7.5 Example Name Pool

```
Thunderhooves
USB Dongle
Sir Trips-a-Lot
Tax Evasion Jr.
Noodle Sprint
WiFi Stallion
Crypto Pony
Procrastination
Debt Collector
Overqualified
Untitled Horse
JPEG Horse
```

### 7.6 Example Description Pool

```
Runs like it owes money.
Powered by oats and poor decisions.
Technically a horse.
Fast in theory.
Financially irresponsible.
Emotionally unstable.
My therapist is a horse.
Sponsored by chaos.
```

---

## 8. Interaction Method

### 8.1 Core Rule

Horses run automatically under normal circumstances. **Players do not need to keep pressing keys the entire time**.

### 8.2 Keyboard Interaction

**Interaction timing**:
- About every 10 seconds, the system gives the racer an interaction opportunity
- When the interaction opportunity appears, the racer screen displays a **3-2-1** countdown
- After the countdown ends, the racer presses the corresponding keyboard key to gain a speed boost

### 8.3 Boost Effect

- Successfully pressing the key within 1 second → that horse gains a **boost**
- Boost duration: about 3 seconds
- Boost distance: about 50% faster than normal

### 8.4 Design Goals

This interaction method should achieve:

- ✅ Low physical burden (no button mashing)
- ✅ Emphasis on timing (the moment of pressing is critical)
- ✅ Understandable for spectators (the 3-2-1 countdown is very obvious)
- ✅ Unlike traditional minigames where players constantly mash keys

---

## 9. Random Event System

Random events are one of the **core entertainment systems** of this game.

### 9.1 Key Characteristics of Events

- ✅ **Clear**: Spectators can immediately understand what happened
- ✅ **Dramatic**: Strong events are very dramatic, but should not directly decide the outcome every time
- ✅ **Easy for spectators to understand**: The main screen can clearly present the event
- ✅ **Strongly tied to the slot machine**: All events are determined by slot machine results
- ✅ **Affected by Luck**: Horses with higher luck benefit more from events

### 9.2 Event Pace

In an ideal 120-second race:

- About every **10 seconds**, there is an interaction opportunity or an event opportunity

### 9.3 Event Trigger Flow

**Each time an event is triggered**:

1. **Event countdown** (5 seconds)
   - The racer screen and the main screen display: 5-4-3-2-1
   - Optional: play countdown sound effects

2. Prompt the racer to press a certain keyboard key (2-second reaction time)

2. **Slot machine spin** (5 seconds)
   - The racer screen and the main screen each display the slot machine in the corresponding split screen
   - Show 3 spinning symbols (animation)

3. **Result settlement** (instant)
   - The slot machine stops and shows the final 3 symbols
   - The event type is determined based on the symbol combination

4. **Event execution** (5 seconds)
   - The horse's position and speed are immediately affected
   - Event text and visual feedback are displayed immediately

### 9.4 Slot Machine Result Rules

The slot machine has 6 different symbols, each representing one event type.

**Result determination**:

| Symbol Combination | Event Strength | Triggered Effect |
|---------|--------|--------|
| Three identical | Strong event | Triggers the strong version of that event |
| Two identical | Weakened event | Triggers the weak version of that event |
| All three different | Nothing | "Safe round" / "Nothing happened" |

**Examples**:
- Slot machine shows: 777-777-777 → three identical → **Strong event (strong version of the 777 Jackpot)**
- Slot machine shows: Wind-Wind-Ghost → two identical → **Weakened Wind event**
- Slot machine shows: Banana-Lightning-Sleep → all different → **Nothing happens**

### 9.5 Event Display Requirements

All events must be reflected in both of the following places at the same time:

1. **Racer screen**:
   - Slot machine results (3 spinning symbols)
   - Event text (such as "Jackpot Boost!")
   - Visual feedback (flash, shake, etc.)
   - Actual impact on the race state (progress bar change, ranking change)

2. **Corresponding split screen on the main screen**:
   - The same slot machine results
   - The same event text
   - The same visual feedback and impact

### 9.6 Number of Events

The system should include **6 types of events**.

Each type of event should define:
- Corresponding slot machine symbol (logo/icon)
- Strong version effect (values)
- Weak version effect (values)
- Main screen display text
- Visible impact on the race (animation or numerical change)
- Interaction with the Luck attribute

---

## 10. Race Logic

### 10.1 State of Each Horse

Each horse needs to maintain at least the following state:

```javascript
{
  laneId: 1-4,
  name: "Funny horse name",
  speed: 1-10,
  luck: 1-10,
  position: 0-100,           // Progress percentage
  currentRank: 1-4,          // Current ranking
  eventEffectState: null,    // Current event effect state
  isBoosting: false,         // Whether currently boosting
  hasFinished: false         // Whether it has reached the finish line
}
```

### 10.2 Race Requirements

- All horses move from left to right
- It should be obvious who is ahead and who is behind
- The finish line should be clearly visible (position = 100)
- The first horse to cross the line is the champion
- Show the complete final order (1st/2nd/3rd/4th)

### 10.3 Position Calculation

Update every frame (assuming 60fps):

```
currentPosition += 
  baseSpeed * speedModifier * deltaTime +
  boostSpeed * (if boosting) +
  eventSpeedModifier * (if affected by event)
```

Where:
- `baseSpeed`: determined by the speed attribute
- `speedModifier`: 1.0 (normal), 1.3 (boosted), 0.5 (slowed), etc.
- `eventSpeedModifier`: determined by the current event

### 10.4 Ideal Race Duration

**Goal**: 120 seconds

- This is the target for race pacing design
- It should be achieved by adjusting baseSpeed and track length
- A deviation of ±20 seconds is allowed (100-140 seconds is acceptable)

---

## 11. Betting and Odds System

### 11.1 Betting Mode

Spectators only bet on the champion (not on ranking, not on performance).

### 11.2 Basic Flow

1. **Betting phase** (before the race)
   - Spectators see the betting interface, which displays the basic information of the 4 horses
   - Spectators choose one horse and enter the number of chips to bet (**flexible number of chips, no upper limit**)
   - The system calculates and displays the odds in real time

2. **Race starts**
   - The host closes betting, and odds are frozen
   - The race proceeds

3. **Race ends**
   - The champion is announced
   - The system automatically calculates and settles payouts

### 11.3 Parimutuel Odds Algorithm

A simple and fair prize-pool model is used.

**Definitions**:
- `Total Pool` = the total number of chips bet by all spectators
- `Horse Bet Total` = the total number of chips bet on a specific horse

**Odds formula**:
```
Odds = Total Pool / Horse Bet Total
```

**Example**:
- Total prize pool = 100 chips
- 40 chips were bet on Lane 1 → Lane 1 odds = 100/40 = 2.5x
- 20 chips were bet on Lane 2 → Lane 2 odds = 100/20 = 5.0x
- 25 chips were bet on Lane 3 → Lane 3 odds = 100/25 = 4.0x
- 15 chips were bet on Lane 4 → Lane 4 odds = 100/15 = 6.67x

**Odds characteristics**:
- The fewer people who bet on it, the higher the odds (higher risk, higher reward)
- The more people who bet on it, the lower the odds (lower risk, lower reward)

### 11.4 Settlement Method

**If a certain horse wins**:

All spectators who bet on that horse receive:
```
Winnings = Bet Chips × Odds
```

**For example**:
- Spectator A bets on Lane 2 (odds 5.0x), wagering 20 chips
- Lane 2 wins!
- Spectator A receives: 20 × 5.0 = 100 chips
- Net profit: 100 - 20 = 80 chips (principal + profit)

**If the bet is wrong**:
- The wagered chips are lost (not returned)

### 11.5 Odds Display

**Pre-race betting interface**:
- Show cards for 4 horses
- Each card displays:
  - Horse name, description, speed, luck
  - Current odds (updated in real time as bets change)
  - Betting input field (players enter the number of chips)
  - Confirm bet button

**During the race**:
- Odds no longer change (already frozen)

**Post-race result interface**:
- Show the final odds (frozen odds)
- Show the champion
- Show the spectator's payout result

---

## 12. Definitions of the 6 Events

### Event 1: 777 / Jackpot Boost
**Symbol**: 777  
**Main text**: Jackpot / Nitro Boost

| Version | Effect | Example Value |
|------|------|--------|
| **Strong (three of a kind)** | Strong nitro acceleration | +50% speed for 2 seconds |
| **Weak (double match)** | Small acceleration | +20% speed for 1 second |

**Luck impact**: Higher luck extends the acceleration duration

---

### Event 2: Wind
**Symbol**: 💨  
**Main text**: Headwind / Blown Back

| Version | Effect | Example Value |
|------|------|--------|
| **Strong (three of a kind)** | Blown far backward | -30% position (pushed back) |
| **Weak (double match)** | Blown back a little | -10% position (pushed back) |

**Luck impact**: Higher luck reduces the backward distance

---

### Event 3: Banana
**Symbol**: 🍌  
**Main text**: Banana Slip

| Version | Effect | Example Value |
|------|------|--------|
| **Strong (three of a kind)** | Severe slip / obvious slowdown | -40% speed for 2 seconds |
| **Weak (double match)** | Slight slip / brief slowdown | -20% speed for 1 second |

**Luck impact**: Higher luck reduces the slowing effect

---

### Event 4: Lightning
**Symbol**: ⚡  
**Main text**: Thunder Shock

| Version | Effect | Example Value |
|------|------|--------|
| **Strong (three of a kind)** | Strong stun or long pause | Stop for 3 seconds |
| **Weak (double match)** | Short stun | Stop for 1 second |

**Luck impact**: Higher luck reduces the stop duration

---

### Event 5: Rocket
**Symbol**: 🚀  
**Main text**: Rocket Burst

| Version | Effect | Example Value |
|------|------|--------|
| **Strong (three of a kind)** | Powerful forward dash | +50% position (directly advanced) |
| **Weak (double match)** | Small forward dash | +20% position (directly advanced) |

**Luck impact**: Higher luck increases the forward distance

---

### Event 6: Spring
**Symbol**: 🌀  
**Main text**: Spring Launch

| Version | Effect | Example Value |
|------|------|--------|
| **Strong (three of a kind)** | Big jump forward | +60% position (directly advanced) |
| **Weak (double match)** | Small jump forward | +30% position (directly advanced) |

**Luck impact**: Higher luck increases the jump distance

## 13. Information Priority

Because racer screen space is limited, the priority should be:

1. **Track and horse** = most important
2. **Progress bar and ranking** = very important
3. **Interaction countdown and key prompt** = important
4. **Slot machine result and event text** = important but can be shown as overlays

## 14. Visual Design Direction

### 14.1 Art Style

- **Pixel style / retro arcade feel**
  - References: Super Mario, Sonic, classic arcade games
  - Pixelated horses, backgrounds, and UI elements

- **Readable from a distance**
  - Font sizes should be large enough (so they are visible in a live demo)
  - High color contrast (dark background + bright foreground)
  - Icons should be clear and easy to recognize

- **Bright, exaggerated, party-like colors**
  - Bright color palette (red, yellow, blue, green, purple, etc.)
  - Avoid looking too dull or gray
  - Use flash, animation, and other visual effects to emphasize a cheerful mood

### 14.3 Visual Performance of the Horse

- **Basic animation**: walking animation (leg movement)
- **Acceleration effects**: speed lines, tail flames, flashes, etc.
- **Event reactions**:
  - Slow: movement becomes slow
  - Boost: more flashes and tail flames
  - Stop: stands still in place, or displays a sleep symbol

### 14.4 Color Scheme

**Suggestion**: Assign different colors to the 4 tracks:

- Lane 1 → Red
- Lane 2 → Blue
- Lane 3 → Yellow
- Lane 4 → Green

Each track's background, horse color variant, and UI elements should use the corresponding color for quick identification.

---

## 15. Multiplayer Architecture

### 15.1 Player Roles and Devices

| Role | Device | Screen | Purpose |
|------|------|------|------|
| Racer 1-4 | Their own computer/laptop | Racer screen | Control their own horse |
| Spectator (multiple people) | Any device | Betting interface + result interface | Bet and watch |
| Host | Any device | Host control panel | Control the pace of the match |
| Audience | No device needed | Main screen (large projection) | Watch |

### 15.2 Data Synchronization

All screens should **synchronize to the same race state**:

- All racer screens show the real-time position of the same horse
- The main screen's four split screens synchronously show all racer screen content
- Slot machine triggers, event execution, and ranking updates are all globally synchronized

**Technical solution**:

- **Pure front-end solution** (usable for MVP): use localStorage or sessionStorage to store shared state

---

## 16. Development Priority Suggestions

Suggested development order (from core to peripheral):

### Phase 1: Core Framework
1. **Project initialization** (React + Vite or Vanilla JS)
2. **State management structure** (define GameState, HorseState, etc.)
3. **Basic UI layout** (racer screen and main screen framework)

### Phase 2: Race Loop
4. **Core race loop** (update loop, calculate horse positions)
5. **Automatic running** (speed attribute controls speed)
6. **Keyboard interaction timing** (3-2-1 countdown + key input handling)

### Phase 3: Attributes and Events
7. **Integrate Speed / Luck attributes** (affect speed and events)
8. **Slot machine system** (12 events, symbol combinations, strong/weak determination)
9. **Event execution** (event effects on the horse)

### Phase 4: Economy System
10. **Betting interface** (choose among 4 horses, chip input)
11. **Odds calculation** (implement Parimutuel mode)
12. **Payout settlement** (winner settlement)

### Phase 5: Completion and Polish
13. **Main screen four-way split-screen integration** (synchronously display 4 racer screens)
14. **Visual effects** (flash, shake, animation, etc.)
15. **Sound effects and feedback** (countdown sounds, event sounds, goofy announcer voice, etc. - optional)
16. **Testing and adjustment** (duration, difficulty, balance)

---

## 17. Summary

This is a **browser-based horse racing party game suitable for offline event showcases**.

### Core Features:

- ✅ 4 racers participate using different devices, each seeing only their own horse
- ✅ Spectators watch all horses on the main screen in a 2×2 split-screen layout
- ✅ Horses run automatically, and players interact via keyboard at specific moments
- ✅ Two attributes, Speed and Luck, affect the race
- ✅ 6 dramatic random events driven by a slot machine
- ✅ A Parimutuel odds system for spectator betting
- ✅ Funny horse names and descriptions create a party-game atmosphere
- ✅ Short 120-second rounds with strong watchability

### Core Development Focus:

- Clarity: all information must be readable from a distance in a live demo
- Pacing: the 120-second race duration should be precisely controlled
- Humor: horse names, descriptions, and event text should be funny
- Spectacle: visual effects and drama should be strong
- Stability for the live demo: avoid bugs and delays

### Estimated Workload:

- **MVP implementation**: 6-8 weeks
- **Visual polish and testing**: 1-2 weeks
- **Online deployment and on-site testing**: 1 week
