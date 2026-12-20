# Feudal

Welcome to **Feudal**! Feudal is a **two-player, turn-based psychological strategy board game** set in a world inspired by feudal Japan. Each player commands six pieces with hidden roles, using tactical movement, special abilities, deduction, and deception to outmaneuver their opponent and achieve victory through multiple paths.

**Rules version:** v1.4.9

[Download Feudal](https://github.com/PlayFeudal/Feudal/releases/latest) · [Terms of Service](https://github.com/PlayFeudal/Feudal/blob/main/TERMS.md) · [Privacy Policy](https://github.com/PlayFeudal/Feudal/blob/main/PRIVACY.md)

## **Contents**

- [Getting started](#getting-started)
- [Game setup](#game-setup)
- [Boards and movement](#boards-and-movement)
- [Roles](#roles)
- [Specialization](#specialization)
- [Killing and frisking](#killing-and-frisking)
- [Reinforcing and summoning](#reinforcing-and-summoning)
- [Castle infiltration](#castle-infiltration)
- [Win conditions](#win-conditions)
- [Match rules](#match-rules)
- [Statistics](#statistics)
- [Achievements](#achievements)
- [Controls](#controls)
- [Board editor](#board-editor)
- [Credits](#credits)

## **Getting started**

Account creation requires agreement to the Terms of Service and acknowledgement of the Privacy Policy. Ordinary game updates do not require renewed acceptance.

### **System Requirements**

- macOS (Apple Silicon or Intel 64-bit) or Windows (x64)
- Java 17 or newer (Java 21 recommended) if using an external Java runtime
- Internet connection for Public and Private lobbies and updates

### **Installation**

Download the appropriate ZIP from the [releases page](https://github.com/PlayFeudal/Feudal/releases):

| Platform | Download |
| --- | --- |
| **macOS (Apple Silicon)** | `Feudal-macos-arm64.zip` |
| **macOS (Intel 64-bit)** | `Feudal-macos-x64.zip` |
| **Windows (64-bit Intel/AMD)** | `Feudal-windows-x64.zip` |

Extract the entire ZIP into a writable folder and launch Feudal. On macOS, `Feudal.app` is self-contained and can be moved out of the Feudal folder, including into Applications. On Windows, keep the application, installation marker, and accompanying data and libraries together. A compatible Java runtime is included in the packaged downloads.

Feudal checks for updates automatically. Enable **Include prerelease updates** in Settings to receive experimental releases; disabling it does not downgrade an installed prerelease. Select **Check for Updates** or click the main menu version number to check manually and view release notes. Updates may include required intermediate versions or special editions. Automatic updates require a writable installation. On macOS, move Feudal to its intended location in Finder if it launches from a temporary location.

### **User data**

Settings, custom boards, saved replays, statistics, achievements, and account data are stored separately from the installation and preserved across updates and reinstalls. Only one instance of Feudal may run at a time per operating system user.

| Platform | User data folder |
| --- | --- |
| **macOS** | `\~/Library/Application Support/Feudal/` |
| **Windows** | `%APPDATA%\Feudal\` |

Custom boards and saved replays are stored in the `Boards` and `Replays` folders, respectively. Existing user data is migrated automatically when updating from older releases.

### **Playing a match**

In the **Host** tab, select a lobby type, game mode, board, and turn time limit, then start hosting. Standard begins with two setup phases before normal gameplay. Random skips these phases.

| Lobby type | Instructions |
| --- | --- |
| **Public** | Create a lobby listed in Public Rooms. Other players can join from the list or enter its four-letter room code. |
| **Private** | Create an unlisted lobby and share its four-letter room code with the other player. The host must approve join requests. |
| **Direct IP** | Share your reachable IP address with the other player. |
| **Local** | Start a two-player match on the same device. No network connection is needed. |

In the **Join** tab, enter a room code, IP address, or hostname, then select **Join**. You can also select an available lobby from **Public Rooms**, which lists the host, board, turn time limit, game mode, and room code, or select **Join Random Game** to join a random available public lobby. Room codes are not case-sensitive.

Public and Private lobbies do not require port forwarding. Direct IP uses port `21826` and requires a reachable connection over a trusted network. Online players must use compatible versions, builds and network protocols. Compatible special editions can play together. The host must keep Feudal running throughout the match.

Bans restrict Public and Private hosting, joining and reconnection, but do not restrict Direct IP, Local or Solo play. See the Privacy Policy for moderation and data retention details.

Open **Profile** from the top left of the main menu. A registered account is required to play. Log in or create an account when starting Feudal without a saved session. Registered names are unique (case-insensitive), 3–20 characters, and allow English letters, numbers, hyphens and spaces. Typing an underscore enters a space.

Initial login and registration require an internet connection, but Local and Solo play remain available offline after login. Contact the administrator for password resets if account ownership can be established.

Profile supports account switching, crest and color selection, player search and account management. Up to six accounts may be saved per device user. Signing out frees an account slot. Display names may be changed once every 24 hours. Account registration and failed login attempts are rate-limited. Completed Online and non-Practice Solo match progression synchronizes across devices using the same account.

Signing out requires an internet connection and successful synchronization. Replays, custom boards and settings are preserved; logging back in restores synchronized progression. Deleting an account requires password confirmation and permanently removes account progression. See the Privacy Policy for details.

In Local mode, the current player's view remains visible after their turn. Select **Pass View** or press **Space** or **Enter** to hide the board. The next player selects **Continue** or presses either key again to see their own perspective. Passing the view does not pass the turn. Pass View is also available during Draft and Disruption.

### **Solo**

In the **Solo** tab, select an engine difficulty, board, turn time limit, and game mode, then select **Start Game**. Solo matches are offline and use the same gameplay rules as multiplayer matches. The engine cannot see unrevealed enemy roles or specializations except at ??? difficulty. The last selected difficulty and Solo game mode are remembered. **Standard** (default) and **Random** disable Undo and count completed matches toward Solo statistics. **Practice** has unlimited time for Draft and Disruption, enables Undo, and excludes every match from statistics and achievements, even if Undo is never used. All game modes support replays and rematches.

| Engine | Difficulty |
| --- | --- |
| **Kasa-obake** | Beginner (default) |
| **Tanuki** | Intermediate |
| **Kitsune** | Advanced |
| **Satori** | Expert |
| **Amanojaku** | Master |
| **Kasa-obake Awakened** | ??? |

All six difficulties are powered by **KasaEngine 2.0**, a shared strategic engine with role inference, tactical evaluation, and strategic planning. Difficulty remains fixed during play, and the engine does not learn persistently from opponents in released Solo gameplay.

Each installation starts with Kasa-obake unlocked. To unlock the next difficulty, win a non-Practice Solo match against the current difficulty on each of the five official boards. Unlocked difficulties persist across compatible updates.

Players may opt in to sharing completed non-Practice Solo match summaries, full replays (including hidden roles), and engine decision diagnostics to improve future versions. Practice and incomplete matches are excluded. Solo remains fully playable offline. See the Privacy Policy for details.

| Engine | Computation limit |
| --- | ---: |
| Kasa-obake | 100 ms |
| Tanuki | 200 ms |
| Kitsune | 400 ms |
| Satori | 800 ms |
| Amanojaku | Adaptive, up to 10 s |
| Kasa-obake Awakened | Adaptive, up to 10 s |

Factions are assigned randomly when starting a Solo match and swapped on rematch. The human player's perspective remains visible throughout the match. **Thinking…** appears during the engine's turn. Chat, ping indicators, and Pass View are not used in Solo.

## **Game setup**

The two factions are **Shinto** and **Buddhist**. Shinto moves first. In online matches, factions are randomly assigned once both players are connected. In Solo, factions are randomly assigned at the start of the match.

Each faction has six pieces: Fox, Koi, Dragon, Phoenix, Crane, and Deer. Each piece is randomly assigned one of the six roles, with **exactly one of every role per faction**. The identity of a piece does not determine its role. Each Ninja is also randomly assigned a specialization, and the two opposing Ninjas cannot have the same special role.

In **Standard** (default), players can swap roles during Draft and Disruption before gameplay begins. In **Random**, roles are randomly assigned and both setup phases are skipped. In **Practice**, Draft and Disruption have no time limit.

In Random, except in Local and board playtests, your own pieces' roles are initially **Hidden**. Click any friendly piece to reveal all of your own pieces' roles and abilities and commit to the match. Both players must reveal their roles before gameplay can begin. In Local, Standard, Practice and board playtests, your own pieces' roles and abilities are visible immediately. Your opponent's roles remain hidden until revealed. **Revealed pieces remain revealed**, even if captured or reinforced.

Players alternate turns, taking one legal action at a time by moving, killing, frisking, reinforcing, or summoning. *There is no voluntary turn pass.*

### **Draft**

During **Draft** in Standard, each player has twice the turn time limit to swap the roles of their own pieces, then the turn time limit to make up to three swaps of the opponent’s hidden roles in **Disruption**. Both timers are rounded up to the nearest 10 seconds. Unlimited turn time and Practice have no time limit for either phase.

Select two pieces to swap roles without moving them; Ninja specializations follow the role. Press Ctrl/Cmd+Z to undo your last swap within the current phase, or select **Ready** to finish early. In Standard, time expiration automatically readies the player. In Practice, select **Ready** to proceed without a countdown.

Disruption swaps take effect when both players finish; the regular turn timer and replay begin after setup. In Standard, leaving before your first Ready does not record a loss; after readying, leaving is a concession. Local players take turns privately during each phase.

## **Boards and movement**

A board consists of tiles joined by connections. Two tiles that appear next to each other are not necessarily connected.

| Tile | Appearance | Function |
| --- | --- | --- |
| **Field** | White | N/A |
| **Base** | Black | Starting position and friendly reinforcement destination |
| **Castle** | Black with crown | Starting position, friendly reinforcement destination, and enemy infiltration target |
| **Castle Wall** | Black with striped crown | A protected castle tile that normally prevents enemy entry and actions |
| **Portal** | Black and white swirl | Permits movement to any other portal without movement cost |
| **Wind Shrine (+)** | Shrine ring with plus sign | Increases the wind level by one while activated |
| **Wind Shrine (-)** | Shrine ring with minus sign | Decreases the wind level by one while activated |
| **Water Shrine** | Shrine ring with anchor | Permits entry onto Water |
| **Water** | Breaking wave | Permits entry onto other Water and only one piece per faction may occupy or traverse Water at a time |
| **Fire** | Red flame | Weakens pieces landing on it; already Weakened pieces entering Fire are killed, except Daimyo |
| **Thicket** | Green bamboo | Causes Entangled when landed on or necessarily traversed, except Tengu |
| **Debris** | Fractured stone | Ends movement on entry and limits movement from it to one tile, except Tengu |
| **Fire Shrine** | Fire altar | Eruption while activated |
| Connection | Appearance | Direct | Function |
| --- | --- | --- | --- |
| **Path** | Solid | Yes | N/A |
| **Trench** | Dashed | No | Permits movement through enemy Castle Walls |
| **Wind Path** | Wavy | Yes (directional) | Movement depends on the wind level |
| **Slope** | Solid with two chevrons | Yes | Free downhill movement; can displace pieces farther downhill |

- Moving across a connection costs one movement point, except when moving downhill on a Slope, crossing a Wind Path during Turbo Winds without Tengu possession, or when Kappa moves between Water tiles.
- Pieces are considered directly adjacent if there is a direct connection from one piece's tile to the other's that permits traversal under the applicable connection and Water restrictions, regardless of destination occupancy. Direct adjacency may be directional.
- Pieces normally cannot move through occupied tiles.
- Moving through Thicket only causes Entangled if no legal route to the destination avoids Thicket.
- Pieces can enter enemy Castle Walls through Trenches without destroying the walls.
- Base, Castle, Castle Wall, Portal, and Water cure Weakened upon landing.
- Pieces starting on a Castle or Castle Wall *at the very beginning of the game* have a default movement of 1-2 tiles, regardless of role.
- The same complete game state may occur **at most three times**. An action that would produce a fourth occurrence is illegal.

### **Official boards**

| Board | Dimensions | Features |
| --- | --- | --- |
| **Hachiman Battlefield** | 6 × 10 | Castle Walls and Portals |
| **Fujin Valley** | 8 × 10 | Portals, Wind Paths, and Wind Shrines |
| **Ryujin Islands** | 8 × 11 | Water, Water Shrines, and Wind Paths |
| **Kagutsuchi Mountain** | 8 × 10 | Fire, Debris, Fire Shrines, Slopes, Trenches, and Portals |
| **Inari Forest** | 12 × 9 | Thicket, Trenches, Water, Water Shrines, Fire, Debris, Fire Shrines, and Slopes |

### **Wind level**

The wind level is shared by both factions and starts at 1. It increases by one for each activated Wind Shrine (+) and decreases by one for each activated Wind Shrine (-).

| Wind level | Name | Wind Path appearance | Movement |
| --- | --- | --- | --- |
| -1 | Reversed Winds | Reversed arrowhead | Against the original direction |
| 0 | Gentle Winds | Arrowheads on both ends | In either direction |
| 1 | Active Winds | Single arrowhead | In the original direction |
| 2 | Turbo Winds | Double arrowhead | In the original direction without movement cost |
| 3 | Overbearing Winds | No arrowheads | No movement across Wind Paths |

Positive and negative Wind Shrines can only be activated when they are occupied by a piece that started on a Castle or Castle Wall *at the very beginning of the game*. The tile's effect ends when the piece moves away or is captured. Passing through a tile does not activate it. Movement uses the wind level at the start of the action, and the wind level is updated after the action is completed. All other pieces treat these tiles as Fields.

Wind Paths cannot connect orthogonally adjacent tiles. Pieces possessed by Tengu treat Wind Paths as normal Paths, regardless of the wind level.

### **Slopes**

Pieces can move downhill along a Slope without spending movement points, but moving uphill costs one movement point. Moving downhill into an occupied tile can push friendly or enemy pieces farther downhill, preserving their order. Each displacement follows another downhill Slope, and requires sufficient space and legal terrain for every displaced piece.

Slopes are direct connections in both directions. Clicking an occupied tile prioritizes a legal Slope push; if no push is possible, the normal action applies. Hold Shift while clicking to bypass a Slope push and perform the normal Kill or Frisk action instead, if legal.

After the first push, the moving piece may continue downhill along the same chain but cannot change to another type of connection during that action. If an empty destination is also reachable without pushing, the non-pushing route takes precedence. Otherwise, multiple legal push routes are resolved in board-coordinate order. Displacement into an enemy Castle counts as infiltration. A Slope has a single downhill direction, each tile may have at most one outgoing Slope, and downhill cycles are not allowed.

### **Eruption**

Fire Shrines can only be activated when they are occupied by a piece that started on a Castle or Castle Wall *at the very beginning of the game*. Eruption remains active while at least one eligible living piece occupies a Fire Shrine. All Debris becomes Fire during eruption. Pieces already on Debris are immediately affected by Fire, as if they had landed on it. When the last eligible piece leaves a Fire Shrine or is removed, eruption ends and Fire Shrines cannot activate for two completed turns. A piece that lands on a Shrine during cooldown must leave and land on a Shrine again after cooldown expires to activate eruption.

### **Status effects**

| Status | Effect |
| --- | --- |
| **Weakened** | Movement range is capped at 1 tile per turn; cannot kill, frisk, or reinforce |
| **Entangled** | Cannot move or perform any actions during its faction's next turn |

## **Roles**

| Role | Default movement | Default ability |
| --- | --- | --- |
| **Shogun** | 1 | Reinforce and summon |
| **Daimyo** | 1-2 | N/A |
| **Samurai** | 1-2 | Kill |
| **Ashigaru** | 1 | Kill |
| **Ninja** | 1 | Specialize |
| **Ronin** | 1 | Frisk |

## **Specialization**

| Special Role | Ability |
| --- | --- |
| **Swordsman** | Kill once |
| **Thief** | Frisk once |
| **Elite** | Move 1-2 tiles per turn |
| **Vengeant** | If killed, then the killer is also killed |

Reinforcing a Ninja **does not replenish** a spent one-use ability.

### **Last stand**

If a faction's Shogun, Ashigaru, Samurai, and Ronin are all killed, the Ninja **permanently gains the ability to kill**.

- Swordsman and Thief lose their specialties and receive the killing ability instead.
- Elite and Vengeant keep their specialties in addition to their new killing ability.

## **Killing and frisking**

### **Killing**

A piece with the ability to kill can kill an enemy piece directly adjacent to it. The killer moves to the killed piece's position, and the killed piece is removed from the board. If the killed piece is a Vengeant Ninja, then both pieces are killed instead.

An enemy Castle Wall can also be "killed," which changes all of the enemy's Castle Wall tiles into Castle tiles without moving the killer or killing any piece that may occupy the Castle Wall.

### **Frisking**

A piece with the ability to frisk can frisk an *unrevealed* enemy piece directly adjacent to it. The frisked piece is revealed.

If the frisked piece is a Daimyo, **the Daimyo kills the frisker**. If the frisker is on a tile that the Daimyo can’t move to, the frisker is killed without the Daimyo moving. If a Daimyo infiltrates an enemy Castle when it kills the frisker, it reveals any enemy piece before the start of the Daimyo's faction's next turn.

### **Cooldowns**

Kill and frisk cooldowns are **separate and shared by all pieces of a faction**. Pieces with the corresponding ability can only perform a kill or frisk action when its cooldown is zero.

**Every move or action** reduces the acting faction's cooldowns by 1, down to zero. Killing sets the acting faction's kill cooldown to 2. Frisking sets the acting faction's frisk cooldown to 2, unless it has been disabled.

When a Daimyo kills its frisker, it **bypasses the kill cooldown** but still sets its faction's kill cooldown to 2.

## **Reinforcing and summoning**

### **Reinforcing**

A faction with a living Shogun can restore a killed friendly piece or rebuild its Castle Walls.

- **Reinforce a piece:** Select a captured friendly piece and place it on an empty friendly Base, Castle, or Castle Wall. The restored piece retains its role, specialization, revealed status, and original movement attributes.
- **Reinforce a wall:** Select the Shogun and *right-click* a friendly Castle while the faction's wall is down. All original friendly Castle Wall tiles are restored. Castles that never had a wall do not gain a wall.

Both types of reinforcement have the same cost:

- If the Shogun is *hidden*, it becomes revealed.
- If the Shogun is *already revealed*, it is captured as the cost of reinforcement.

### **Summoning**

A faction may sacrifice its living, *unrevealed* Shogun to summon a spirit that possesses one of its living pieces other than the Shogun or Daimyo. The possessed piece and Shogun are revealed, and the Shogun is killed.

| Spirit | Ability | Additional summoning condition |
| --- | --- | --- |
| **Yokai** | Move 1-3 tiles per turn | None |
| **Tengu** | Move through occupied tiles; ignore Castle Wall, Wind Path, Water, Fire, Thicket, and Debris functions | None |
| **Kappa** | Cannot be killed on Water, moves between Water tiles without movement cost, and occupies Water without a ship; can only leave Water through Water Shrines, becomes Weakened on Fields | Shogun has occupied Water for at least three consecutive turns of its faction |
| **Oni** | Can push friendly and enemy pieces, cannot kill or frisk, and cannot become Weakened | Shogun has occupied Fire for at least three consecutive turns of its faction |

**Only one spirit** can be active across the entire battlefield at a time. When its host is killed, the spirit disappears.

To summon, select the piece that will be possessed, *right-click* the Shogun, and choose one of the spirits.

Tengu possession immediately cures Entangled.

Kappa cannot leave Water after entering or traversing it in the same turn. Its movement ends when it leaves Water onto a Water Shrine. Kappa can kill and frisk when not Weakened, including on healing tiles. A Kappa entering Water from a Water Shrine can continue moving between Water tiles without movement cost.

### **Pushing**

Oni may use its movement allowance to approach a friendly or enemy piece, then enter its tile and displace the occupying piece along a traversable connection to an unoccupied tile. The displacement must respect the displaced piece's terrain restrictions and cannot return toward the approach tile or the original position of Oni. The player selects the displaced piece's destination. Pushing costs no additional movement points and ends the action. Ordinary Oni pushes displace one piece only and downhill Slope pushes follow the normal automatic chain rules. Oni cannot kill, frisk, or break walls and may itself be pushed. Oni possession immediately cures Weakened.

### **Danger**

A Shogun is **in danger** if an enemy piece is directly adjacent toward it. The enemy's role and ability to attack do not matter. A Shogun **cannot reinforce or summon spirits** while it is in danger.

## **Castle infiltration**

Entering an enemy Castle reveals the infiltrating piece and grants a role-specific bonus ability. Pieces entering enemy Castle Walls through Trenches or while possessed by Tengu also infiltrate them. Passing through an enemy Castle or Castle Wall without ending the action on it does not grant an infiltration bonus.

| Role | Bonus ability |
| --- | --- |
| **Shogun** | Kill |
| **Daimyo** | Reveals an enemy piece |
| **Samurai** | Reveals the pieces it kills |
| **Ashigaru** | Can move +1 tile per turn |
| **Ninja** | N/A |
| **Ronin** | Disables the faction's frisk cooldown |

If a Daimyo infiltrates an enemy Castle by moving onto it, it reveals an unrevealed enemy piece, *including killed pieces*, at the end of its turn.

**The bonus ability is lost when a piece is killed.** Each piece can only earn its bonus ability once until it is killed, in which case it can infiltrate again.

## **Win conditions**

A faction wins as soon as it satisfies an applicable win condition.

| Victory | Condition |
| --- | --- |
| **Capture** | The enemy Shogun and Ninja are both killed |
| **Conquer** | Your Ninja enters an enemy Castle or Castle Wall |
| **Costly** | Your Daimyo is killed |
| **Court** | Reveal five enemy pieces, including killed pieces |
| **Confine** | The opponent does not have any legal moves or actions |
| **Concede** | The opponent voluntarily concedes |
| **Clock** | The opponent runs out of time |

**There are no draws.** If both factions satisfy a win condition simultaneously, Buddhist wins. Online, Solo, spectator, Personal Replay, and Spectator Replay game-over screens display **VICTORY** or **DEFEAT** from the viewed player’s perspective. Local matches and their replays, as well as Public Replays, display the winning faction.

## **Match rules**

- **Undo:** Both players must agree to reverse the most recent gameplay action. A declined Undo cannot be requested again by the same player until another gameplay action occurs. In Practice Solo, Undo needs no approval and restores the preceding human decision point, including any engine reply; it is available after a human action and can be repeated. Standard and Random Solo disable Undo.
- **Leave Match:** In Random, each player may leave before revealing their own roles without a win, loss, statistics record, or saved replay. In Random Local, opening a private view automatically commits that player to the match. In Standard, leaving before the first Ready does not record a loss. In Practice and board playtests, a player may leave before their first accepted gameplay action. Undo does not restore eligibility to leave without conceding. The remaining online player returns to the waiting lobby under the usual lobby ownership rules.
- **Concede:** Either player may concede without the opponent's approval. Concession ends the match and cannot be undone.
- **Rematch:** After a match ends, both players can agree to play again on the same board. Factions are swapped, and roles are randomized again. Rematch requests expire after 30 seconds. A declined, expired, or withdrawn rematch request starts a 10-second cooldown for the requester. In Solo, the engine automatically accepts a rematch.
- **Reveal Pieces:** After a match ends, both players can agree to reveal all pieces throughout the entire replay history. Reveal Pieces requests can be withdrawn and expire after 30 seconds. An expired or withdrawn request starts a 10-second cooldown for the requester. A declined request cannot be requested again by the same player. Undo is no longer available once all pieces are revealed. In Solo, the engine automatically accepts Reveal Pieces, allowing a fully revealed Public Replay to be saved locally; this does not publish or upload the replay.

### **Turn time limit**

In the Host or Solo tab, choose Unlimited (default), 10 seconds, 30 seconds, 1 minute, and a custom time limit (2 minutes by default, up to 59:59). Click the custom field to edit it. The timer starts once both players have completed setup in Standard or Practice or revealed their roles in Random, then resets at the start of each turn. A player must complete all actions before time runs out.

The timer continues while viewing menus or replays. In Local mode, after the opening turn, the next player's timer starts when they select **Continue**. An accepted Undo restores the previous turn's remaining time.

### **Disconnects**

**Online matches pause if a player disconnects.** Automatic reconnection is available while the original host remains running and the reserved seat is valid. Manually rejoining using the same room code or host address may also restore the match. Leaving a completed match requires confirmation.

If a player leaves after a match ends, the remaining player returns to the waiting screen after 5 seconds. In Public and Private lobbies, the room code, board, game mode, and turn time limit are retained, and the remaining player becomes the host. Public lobbies are listed again in Public Rooms. Private lobbies still require host approval. In Direct IP lobbies, the lobby reopens only if the original host remains. A new match begins with randomly assigned factions once another player joins.

### **Replay**

**Replay** lets players review previous states from their own perspective without changing the game. It does not reveal previously hidden enemy information unless both players agree to reveal all pieces after the match ends.

Select **Save Replay** after a match ends to save the replay as a *Personal Replay*, or a *Public Replay* if all pieces have been revealed. Personal replays are shown in black, and Public replays are shown in red. Saved replays include the display names of both players, or their faction names in Local mode. Solo replays use the saved display name (or Guest if blank) and the selected engine name. Default filenames include the players’ names, board, replay type, date and time.

Saved replays can be played, renamed, or deleted from the replay library using the play, pencil, and trash icons, respectively. Click a replay to select it and click it again to view it. Multiple replays can be selected by dragging or holding Shift while clicking. Use the search field to find replays by filename and scroll or drag the scrollbar to browse the library.

Use the timeline or playback controls to browse a replay manually or automatically. Click the center playback button to cycle through normal playback (1×), fast playback (2×), and pause.

Select one or more saved replays and select **Export Replay** to copy them as `.replay` files to a folder. Select **Import Replay** to add one or more replay files to the library. Invalid or unsupported files are rejected, and duplicate filenames are numbered without replacing existing replays.

Personal, Public and Spectator Replays retain their original perspective and visibility; exported files contain player names, saved profile links (if present), and the information in the saved replay, including private roles in Personal Replays. Only share replays you intend others to view.

To report a bug, select **Report Bug** in Settings, choose a category, describe the issue (including how to reproduce it, if possible), optionally attach a saved replay (up to 4 MB), then confirm submission. An internet connection and registered account are required. Bug reports are private to Feudal administrators. Confirmed reports may qualify for the Silk crest.

### **Chat**

Friends can send direct messages through the chat icon in the Friends menu. Direct messages are automatically deleted after 7 days, except evidence included in a player report.

Select **Chat** or press **T** to open chat in an online match. There is a button to mute/unmute the opponent's chat messages. The chat panel displays a typing indicator while the opponent is actively editing a message; it disappears after inactivity, sending, or disconnection.

Type an emoji shortcode such as `:skull:` or `:fire:` in chat. Type `:` followed by a letter to search for emojis, use the arrow keys to select a suggestion, and press Tab or Enter to insert it. Esc closes the suggestions. Pasted Unicode emojis are also supported.

Click a player's name or crest in authenticated relay chat to open their public profile. Select the red flag icon to report the player, choose a reason, optionally add details, and confirm submission. Recent chat evidence may be included. Reports do not automatically result in bans.

### **Notes**

*Right-click* an enemy piece to open its notes. Multiple suspected roles can be selected, and clicking a selected role deselects it. The suspected roles replace **Hidden** when hovering over the piece (e.g. *Samurai/Ashigaru/Ninja?*). Once the piece is revealed, its actual role is shown instead.

Additional notes can be written in the same panel. Drag the heading to move the panel or drag its bottom-right corner to resize it.

Notes are **private** and can be edited during either player's turn without affecting gameplay. Notes are retained after Undo or reconnection but are cleared when starting a rematch or leaving the match.

### **Indicators**

**Legal-action indicators** are red dots. The **last-action indicators** are boxes, which are black for movement, red for killing, blue for frisking, green for reinforcement, purple for possession, pink for pushed pieces, and gray for swapping roles in Draft and Disruption. When a Castle Wall is destroyed, only the Castle Wall's tile is indicated.

Hover over a tile to highlight its connections in red. Enable **Show role labels** in Settings to display visible roles throughout the match, including Draft. This setting is off by default.

In online matches, **ping indicators** appear beside both players’ display names. Hover over an indicator to view the corresponding ping in milliseconds. Hover over your own indicator to also view the response time of your last action.

## **Statistics**

Select **Statistics** on the main menu to view your online performance and individual opponent statistics.

| Tab | Contents |
| --- | --- |
| **Overview** | Overall performance, winning streaks, win conditions, and match details |
| **Gameplay** | Actions, factions, game modes, and turn time limits |
| **Roles** | Role performance, specializations, and spirits |
| **Boards** | Performance on individual battlefields |
| **Opponents** | Performance against individual opponents |
| **History** | Individual match records |

Statistics are recorded automatically for completed online and non-Practice Solo matches. Solo results appear in **History** and the individual engine entries in **Opponents**. They do not contribute to Overview, Gameplay, Roles, or Boards. Practice Solo matches, Local matches, and playtests are excluded, and saved replays do not contribute to statistics.

Statistics are stored locally and preserved across updates. Opponents are identified by persistent player identities rather than display names whenever possible.

## **Achievements**

Select the trophy beside Statistics on the main menu to view the **105 achievements**, organized into General, Strategy, Roles, Spirits, Boards, and Solo. Locked hidden achievements show their names but conceal their conditions and progress until unlocked.

Non-Solo achievements are earned only in completed online matches. Solo achievements require completed non-Practice Solo matches.

Achievements can only be earned on an **official board**, except Cartographer, which requires winning on a custom board. Custom board matches continue to contribute to eligible statistics.

Matches ending by **Concede or Clock qualify for earning achievements only if at least 40 turns have been completed**, except Time's Up, which has no minimum turn requirement. Losses by Concede or Clock reset applicable achievement winning streaks and The Gauntlet regardless of the number of completed turns.

Updating KasaEngine resets only the Kasa-obake Awakened achievements and The Gauntlet. All other achievement progress and match statistics are preserved.

Achievements and cumulative progress are stored independently of statistics. Practice, Local, and playtests do not contribute to achievements. An accepted Undo reverses progress from a reverted result. Notifications for achievements appear after matches.

## **Controls**

| Control | Function |
| --- | --- |
| Hover over a tile | Highlight its connections |
| Hover over a piece | View its known role and abilities |
| Left-click a friendly piece | Reveal all friendly roles if Hidden; otherwise select or deselect it |
| Click a destination or drag a piece onto it | Move, kill, frisk, or reinforce; prioritize Slope pushes |
| Shift + click an occupied tile | Bypass a Slope push and perform the normal Kill or Frisk action |
| Right-click a friendly Castle with the Shogun selected | Restore Castle Walls |
| Right-click the Shogun with an eligible piece selected | Open spirit menu |
| Click an occupied tile with Oni selected, then click a legal displacement tile | Push; right-click to cancel destination selection |
| Right-click an enemy piece | Open its notes |
| Click an unrevealed enemy after Daimyo infiltration | Reveal that piece |
| Left / Right arrows | Browse replay history |
| Shift + Left / Right arrows | Jump to the first or latest snapshot (Live during a match) |
| Up / Down arrows | Set replay speed to 2× or 1× |
| Replay timeline and playback controls | Browse replay history or toggle autoplay |
| Live or click outside the replay controls | Return to the live board during a match |
| Back | Return to the replay menu when viewing a saved replay |
| Space | Toggle autoplay at the selected speed while viewing a replay |
| Space / Enter | Pass View or Continue in Local mode |
| T | Open or toggle chat in online mode, when not typing |
| Up / Down arrows | Scroll through the Rulebook |
| Shift + Up / Down arrows | Jump to the top or bottom of the Rulebook |
| Ctrl / Cmd + F | Search the Rulebook or replay library while it is open |
| Enter / Shift + Enter | Find the next or previous match while searching the Rulebook or replay library |
| Space | View a single selected replay in the replay library |
| Enter | Rename a single selected replay in the replay library when not searching |
| Backspace / Delete | Delete selected replays |
| Ctrl / Cmd + A | Select all replays in the replay library when not searching |
| Esc | Close the active menu, return from replay, or request to concede or leave the match |

## **Board editor**

Create custom boards by selecting **Editor** on the main menu.

A valid board must have:

- A nonempty title and dimensions between 1 and 15 tiles on each axis.
- Exactly four Bases and two Castles or Castle Walls on each faction's side.
- At most two Wind Shrines of each polarity per board.
- No Wind Paths between orthogonally adjacent tiles.
- Every existing tile mutually reachable through paths, trenches, or Wind Paths, ignoring wind direction for validation. Water can only be entered from Water Shrines or other Water tiles.

The tools are divided into **Tiles**, **Connections**, **Elements**, and **Selection**. Select is the default tool. Click the selected tool again to return to Select, except the Shrine tool cycles through positive Wind Shrine, negative Wind Shrine, Water Shrine, and Fire Shrine. Switching between Select and Move preserves the current selection.

Click a cell or drag across a region with Select to select cells, including empty cells. Hold Shift to add or remove individual cells or regions from the selection. With Move, drag from within the selection to move it. If nothing is selected, Move can select a single cell. Moving a selection preserves its connections, while copying a selection preserves the connections between its copied tiles.

Select **Symmetry** to cycle between None, Horizontal, Vertical, Horizontal and Vertical, and Rotational symmetry. Symmetry applies to tile placement, erasing, and connections. Wind Path and Slope directions are mirrored accordingly.

Drag a handle on any edge of the board to add or remove rows or columns, then confirm the new dimensions. Tiles and connections outside the new bounds are removed when reducing the board size.

| Control | Function |
| --- | --- |
| Click with a tile tool | Place or replace a tile; clicking a matching tile selects it instead |
| Drag with a tile tool | Fill empty cells; Castle and Castle Wall can also replace each other |
| Click two tiles with Path selected | Toggle a chain of Paths through all existing tiles on the straight line between them |
| Click two tiles with Trench, Wind Path or Slope selected | Toggle their connection |
| Drag with Path selected | Connect consecutive tiles along the stroke |
| Drag with Trench, Wind Path or Slope selected | Connect the first tile to the last tile (directional for Wind Paths and Slopes) |
| Right-click or right-drag | Erase tiles and their connections without changing tools |
| Click or drag with Eraser selected | Erase tiles and their connections |
| Click or drag with Select selected | Select a cell or rectangular region |
| Shift-click or Shift-drag with Select or Move selected | Add or remove cells from the selection |
| Drag with Move selected | Move the selection |
| Arrow keys | Move the selection with Select or Move selected |
| Scroll | Cycle through tools within the current category |
| V / M / E | Select / Move / Eraser |
| H | Cycle symmetry modes |
| Ctrl / Cmd + A | Select all existing tiles |
| Ctrl / Cmd + C / X | Copy / Cut the selection |
| Ctrl / Cmd + V | Paste at a single selected cell or choose a destination |
| Backspace / Delete | Delete selected tiles and their connections |
| Ctrl / Cmd + Z | Undo |
| Ctrl / Cmd + Y or Ctrl / Cmd + Shift + Z | Redo |
| Ctrl / Cmd + N | New board |
| Ctrl / Cmd + O | Open board |
| Ctrl / Cmd + S | Save |
| Ctrl / Cmd + Shift + S | Save As |
| Ctrl / Cmd + P | Playtest |
| Enter | Validate the board |
| Esc | Cancel an unfinished operation, clear the selection, or leave the editor |

When saving an untitled board under a new filename, its display title is set to that filename automatically.

Select **Playtest** to start a Local match on the current board without saving it. The board must be valid, and the match uses an unlimited turn time limit. Leaving the playtest returns to the editor with the board and its unsaved changes preserved.

**Official boards are protected and cannot be overwritten or deleted**, but can be opened and saved under a new name using **Save As**. Select a saved custom board in the Host tab to play on it.

## **Credits**

- **Game design and development:** PlayFeudal
- **Emoji graphics:** [Twemoji](https://github.com/jdecked/twemoji) by Twitter and Twemoji contributors, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Shortcode data adapted from [EmojiBase](https://github.com/milesj/emojibase) (MIT).
- **Music:** *Eight Heavenly Banners*, *Spirits in the Wind*, and *Divine Tides* by PlayFeudal

Built with [Processing](https://processing.org/).
