"# gtasim" 

## Account setup

The game stays on static hosting and continues to use Supabase Auth for existing accounts, saves, friends, and chat. New players sign up with a username and password, without entering an email address. Usernames are mapped internally to non-deliverable Supabase Auth addresses; players do not receive email. A database trigger adds new Supabase Auth users to the game access list. Admins can also create accounts from the in-game admin panel through a Supabase Edge Function; no Render server or separate game host is needed.

1. Run the full [Supabase schema](./supabase-schema.sql) in the project's Supabase SQL Editor. It seeds the private game access list from existing Supabase accounts, preserves their access, and automatically allow-lists future signups.
2. In the Supabase Dashboard, enable public email sign-ups and disable **Confirm email** under **Authentication → Settings**. Disabling confirmation is required because new accounts use non-deliverable internal addresses. Existing email-based accounts can still sign in with their real email.
3. Install and authenticate the [Supabase CLI](https://supabase.com/docs/guides/cli), then link the project:

   ```sh
   supabase link --project-ref uomfcfeqzivcsbsakpgh
   ```

4. Configure the comma-separated email address(es) allowed to administer account creation. Use the email address of an existing Supabase account:

   ```sh
   supabase secrets set GAME_ADMIN_EMAILS="admin@example.com"
   ```

5. Deploy the function:

   ```sh
   supabase functions deploy admin-users
   ```

   [`supabase/config.toml`](./supabase/config.toml) disables gateway JWT verification for this function because it validates the Supabase access token itself. The service-role key stays server-side in the Supabase Edge Function environment and must never be added to either HTML file.
   Regular player sign-in checks access through the `is_game_access_allowed()` database function installed by the schema; the Edge Function is needed for in-game admin tools, not ordinary player access.
6. Publish the updated `index.html`, `afterhours-game.html`, `custom-car.glb`, and `sw.js` to the existing static host. Sign in with an email configured as `GAME_ADMIN_EMAILS`; the **Account & character** panel will show the admin form.

The public sign-up form accepts any non-empty username, including spaces, punctuation, and emoji; usernames are case-insensitive and surrounding whitespace is ignored. The game maps each normalized username to a deterministic internal Supabase Auth address so duplicate names cannot sign up twice. Passwords must be at least 6 characters, and Supabase Auth's minimum password length must also be set to 6 or less. Public Auth rate limits still apply. The admin form creates a confirmed Supabase Auth user and adds the email to the private game access list; it also lets an admin revoke game access without deleting the Supabase account. Username accounts have no email-based password recovery, so forgotten passwords require administrator help. All current Supabase users are initially allow-listed by the schema migration. The allow-list is enforced in the game and by restrictive database row-level security policies. Guest/local play remains available.

## Controls

- On foot and in ground vehicles: **Left Arrow/A** turns or moves left; **Right Arrow/D** turns or moves right. In vehicles, **W** accelerates and **S** brakes while moving forward and reverses once nearly stopped.
- Aircraft: **W/Up** ascends while tilting the main rotor forward to move ahead; helicopters do not reverse, and **Space** descends/lands. The helicopter auto-levels, **A/D** turn, and **Q/E** slide via the tail rotor. On touch screens, use the left flight stick to move and turn, and the right-side controls to ascend, land, and slide. The flight gauge displays ground clearance, heading, vertical speed, and rotor speed.
- The in-game clock starts at **08:00** and runs through a full 24-hour day in 24 real minutes, with gradual dawn, daylight, sunset, and night lighting.
- Wanted level is shown in the left HUD. Higher wanted levels add faster foot pursuits and police cruisers that chase and ram your vehicle.
- Find **Police Station** in the landmark list and set a GPS route. At the entrance, press **E** (or touch **ENTER**) to open reception; pay ₦20,000 per active wanted star to clear your wanted level. You need enough cash to cover the full fine.
- Graphics start at **Detail** on desktop and **Balanced** on touch devices; adaptive rendering lowers quality if performance drops.
- Find **Crew House** in the map's landmark list, set a GPS route, then press **E** (or touch **ENTER**) at the house to register a crew and choose its color. The house offers neighborhood patrol, supply-run, and block-hold missions for cash and reputation.
- Crew name, color, reputation, and completed missions save on the device and with the signed-in cloud save. Gang missions are currently solo.
- Friends, direct messages, and live friend locations require signing in. Open **Friends** while another signed-in player is online to send a request; after they accept, use **DM** or **TRACK**. Tracking opens the friends radar and GPS arrow. Friends who are offline cannot appear at a live map location.
- Open the **⚽ Football Career** button from the game menu to create a saved player, choose a position, and progress through Academy Prospect, Reserve Player, First-Team Starter, and Lagos Star. The career has separate money, fitness, energy, mood, reputation, match results, and attributes.
- Follow GPS to the **Academy Training Ground** for a live ball trial. Move with the normal walking controls or touch stick; press **J/SHOOT** to shoot and **E/PASS** to pass. Score three goals or play out the 90-second drill to earn skill progress and career funds.
- Play an on-foot, timed 3-a-side match at Lagos National Stadium, Island Arena, or Surulere City Stadium. Move around the pitch with **WASD / arrow keys** or the touch stick; **E** passes to a teammate and **J** shoots. The ball starts within reach and has a bright floating locator. Opponents and teammates chase and play the ball. Match score, player goals, wellbeing, reputation, wages, and promotions update your saved career. Matches last 2:30; walk to a stadium or use its GPS button in the career panel.
- Visit Iron Palm Fitness, Lagoon View Hotel, The Velvet Room, Surulere Cinema, or Mama Suya and use their career activity option. Workouts, rest, meals, movies, and dancing have different costs and wellbeing effects; club dancing uses an in-game dance animation.
- Career funds can buy vehicles that join the city garage and purchase residences: the starter apartment, City Villa Estate, and Lagos Mansion Estate. The villa and mansion are walkable city landmarks; press **E** at either entrance to open career ownership. The starter apartment uses the existing home interior, while bespoke villa/mansion interiors are not part of this first pass. Career progress is saved locally and included with signed-in cloud saves; it uses a separate wallet from sandbox cash.
- The Lagos Auto Showroom also sells the **Ferrari Purosangue**, built from the supplied vehicle mesh. Its Rosso Corsa body, smoked glass, dark tires, alloy wheels, and lights are stored as an indexed `custom-car.glb` alongside both game pages.
- Three large football stadiums have been added as city landmarks, with floodlight towers, multi-tier stands, pitch markings, goals, and GPS entrances. The playable career match is a compact 3-a-side arcade simulation, not full 11-a-side FIFA-style gameplay.

## War mode

Open the **⚔️** button from the game menu to enter a separate combat arena without leaving the existing game page. Choose **Team Deathmatch** (one player with two AI allies against three AI soldiers; first team to 12 eliminations, with a four-minute limit) or **Infected Survival** (five escalating zombie waves). The arena has battle-damaged buildings, drifting smoke, flickering firelight, burning debris, an APC, and a tank. War Mode uses smoother acceleration and stopping, sprinting, a sprint-slide, a closer shoulder camera with recoil, and improved aim while aiming (right mouse on desktop; hold **AIM** on touch). Soldiers strafe, keep their distance, and are less accurate against a moving player; incoming damage gets a directional screen-edge cue. On touch screens, hold **RUN** and tap **SLIDE**. A temporary rifle, SMG, and shotgun loadout is supplied and restored when returning to Lagos. War mode is solo against bots; it does not start an online match. Use **J/FIRE** to shoot and **E/ENTER** near a vehicle to drive it.
