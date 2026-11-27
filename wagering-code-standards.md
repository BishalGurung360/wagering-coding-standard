---
title: Wagering Platform — Review Standards
status: in progress (built 2026-09-15 from live PR-review sessions; extended 2026-09-17, 2026-09-23,
  2026-09-24, 2026-09-25, 2026-09-30, 2026-10-06, 2026-10-07, 2026-10-08, 2026-10-14, 2026-10-15,
  2026-10-27, 2026-10-28, 2026-11-24)
authority: Bishal's senior reviewer, except where a rule's Source names Bishal himself (R003, R005,
  R006, R010, R011, R012, R013, R014, R015, R016, R017, R018, R019, R020, R021, R022, R023, R024,
  R025, R026, R027)
  — his own standards for his codebase. These rules come from human review, not from a tool.
sync: Lives in a private git repo cloned to ~/.claude/docs on every machine, so it travels and
  there is only ever one copy. If a second copy appears (an older one was recreated by hand at
  C:\Users\samir\.claude\docs\wagering-code-standards.md), delete it and clone this instead —
  divergence is what the repo exists to prevent. Deliberately NOT in techdevnepal/wagering-platform:
  these are personal working notes about review feedback, not team documentation.
---

# Wagering Platform — Review Standards

House rules that a **human reviewer** enforces on `techdevnepal/wagering-platform`.

These are NOT the machine-enforced rules. Those live in the repo at
`.claude/docs/explanation/coding-standards.md` and are gated by Pint / Rector / PHPStan /
arch tests — if a gate is green, that rule is satisfied. **This file covers the things no
gate catches**, which is exactly why the same issues keep coming back in review.

**How to use this file:** read it before writing or editing PHP in this repo, and apply
every rule below without being asked. When a rule here disagrees with the repo's own docs,
say so out loud rather than silently picking one — several of these rules postdate the
repo documentation and the docs need updating to match.

---

## Rules

<!--
Each rule follows this shape. Do not add a rule without a real source —
no rule is inferred from "what a senior would probably say".

### R00N — <short imperative name>
**Rule:** the instruction, stated so it can be followed mechanically.
**Why:** the reviewer's actual reasoning.
**Wrong / Right:** minimal code showing both.
**Scope:** where it applies, and where it does not.
**Source:** PR #NNN comment, or session walk YYYY-MM-DD.
**Conflicts with:** existing repo doc/pattern this contradicts, if any.
-->

### R001 — No invokable single-action controllers; group endpoints as controller methods
**Rule:** A controller holds related endpoints as named methods. For a resource, that is the
resource methods (`index`, `show`, `store`, `update`, `destroy`). Do **not** create a separate
single-action `__invoke()` controller per operation. This applies to **all** controllers, not
just CRUD ones — an endpoint that is not part of a CRUD set still belongs on the controller
that owns its area, as a named method.
**Why:** reviewer's words — *"Create a single controller instead of individual crud
controller. one controller with resource methods."* One file per area keeps the surface
readable instead of scattering it across a directory of near-identical classes.
**Wrong / Right:**
```php
// Wrong — one class per operation
final class ListCmsSettingDefinitionsController { public function __invoke(...) {} }
final class ShowCmsSettingDefinitionController { public function __invoke(...) {} }
final class UpdateCmsSettingDefinitionController { public function __invoke(...) {} }

// Right — one controller, named methods
final class CmsSettingDefinitionController
{
    public function index(...) {}
    public function show(...) {}
    public function update(...) {}
}
```
**Scope:** Applies to every controller written or edited from now on — CRUD and non-CRUD
alike. **Does NOT trigger a project-wide refactor.** The ~60 existing invokable controllers
are left alone; they are converted only in files Bishal explicitly names. Do not open a
sweeping migration, and do not flag existing invokable controllers in unrelated reviews.
**Source:** PR comment on
`app/Modules/Cms/Http/Controllers/Api/V1/Backoffice/ListCmsSettingDefinitionsController.php`.
Scope confirmed by Bishal, session walk 2026-09-17.
**Conflicts with:** the existing codebase — 60 of 125 controllers are invokable single-action,
and they stay that way until named. The repo's `coding-standards.md` takes no position on
controller shape.
**Status:** CONFIRMED (rule + scope), 2026-09-17.

### R002 — Keep derived/option data out of controllers; put it on the enum
**Rule:** Building option lists, labels, or any data derived from an enum belongs on the
enum class as a method. The controller calls it and returns.
**Why:** reviewer's words — *"move this to enum class - do not bloat controller."*
**Wrong / Right:**
```php
// Wrong — controller assembles the options
public function cmsSettingTypes(): JsonResponse
{
    $options = [];
    foreach (CmsSettingType::cases() as $case) {
        $options[] = ['value' => $case->value, 'label' => $case->label()];
    }
    return ApiResponse::success($options);
}

// Right — enum owns it, controller is a plain call
public function cmsSettingTypes(): JsonResponse
{
    return ApiResponse::success(CmsSettingType::formOptions());
}
```
**Scope:** enum-derived data. Generalises to "controllers orchestrate, they do not build" —
confirm how far Bishal wants it taken.
**Source:** PR comment on `app/Core/Http/Controllers/Api/V1/FormOptionsController.php`;
fixed in `cb12fd2b`.
**Status:** CONFIRMED by the fix that landed.

### R003 — No redundant code: a guard that cannot fire does not belong
**Rule:** Do not leave a condition, filter or branch that cannot change the outcome. If the
surrounding code already guarantees the thing, delete it — do not keep it "just in case" and do
not paper over it with a comment.
**Why:** Bishal's words — *"lets not keep redundant codes like this. This will only confuse other
developers when they read my code."* A filter that never excludes anything reads as though the two
cases genuinely mix, so the next reader infers a constraint that does not exist and writes code
defending against it.
**Wrong / Right:**
```php
// Wrong — the endpoint already resolves the event through whereHas('sportEvent'), so every
// selection here is a sports one and the filter excludes nothing.
return Selection::query()
    ->where('event_id', $eventId)
    ->whereNotNull('name')
    ->get();

// Right
return Selection::query()
    ->where('event_id', $eventId)
    ->get();
```
**Scope:** Applies when the guarantee is real — an upstream guard, a DB constraint, or a caller
set that is closed and checked. Verify before deleting: confirm every caller, and confirm with
data where the claim is about data. A guard that is merely *usually* true is not redundant.

**A backoffice endpoint has one caller: the backoffice screen.** So its caller set is closed. A
server-side check that refuses input the screen never sends is a guard that cannot fire, and it
goes. Bishal's words: *"every caller is the screen for the backoffice part. If the backoffice never
sends this, I don't think we need to keep this check here."* The case: a 422 refusing a `player`
rename on a selection with no player, when the Edit dialog only shows the player box on player-prop
rows. Before deleting, confirm in the frontend code that the screen really never sends it.
This does NOT remove validation the screen CAN trip: an empty field the operator clears, or a rename
that clashes with a unique index. Those stay, because an operator can cause them.
**Source:** Bishal, session walk 2026-09-23, on `SelectionRepository::getEventMarketSelections`.
Backoffice extension: session walk 2026-10-11, on `UpdateSportEventSelectionsAction`'s player check.
NOT a senior-review rule — his own standard for his codebase.
**Conflicts with:** nothing in the repo's `coding-standards.md`.
**Status:** CONFIRMED by Bishal, 2026-09-23. Backoffice extension CONFIRMED 2026-10-11.

### R004 — Names say exactly what the thing is, in simple words
**Rule:** Every name — variable, class, method, function — must say exactly what it holds or
does, using **common, everyday English words**. Two parts, both required:

1. **Exact.** The name matches the thing. If a variable holds a `market_definition_id`, it is
   `$marketDefinitionId`, not `$marketId`. Do not shorten a name to a nearby concept.
2. **Simple.** Prefer the plain word over the clever one: `total` not `aggregate`, `create` not
   `instantiate`, `stop` not `terminate`, `next` not `subsequent`, `leftover` not `residual`,
   `use` not `utilise`, `start` not `commence`, `skip` not `omit`. A picture-word counts as a
   clever word too: `parked` makes the reader work out what is being pictured before they can read
   the line, so say the plain fact instead.

**A long name is fine.** Length is never the problem. Being vague or using a hard word is.
`$selectionsWithNoPriceCount` beats `$unpricedCardinality` every time.

**Why:** Bishal's words — *"A variable name must reflect exactly what it holds. No issue with
variable name being long, but it must be simple and clear."* And on vocabulary — *"your english
vocabulary is really strong but ours is not. So a lot of the time you end up using words that are
too complicated for us to understand."* The team reads this code every day and English is not
their first language. A name they have to stop and translate costs more than a long name ever
does. This is also the single thing the senior flags most often in review.

**Wrong / Right:**
```php
// Wrong — shortened to a nearby concept; $marketId means market_key elsewhere in this codebase
$marketId = (string) $selection->market_definition_id;

// Right — exact
$marketDefinitionId = (string) $selection->market_definition_id;

// Wrong — clever words
$aggregatedExposure = ...;
final class TerminateStaleIngestionRunAction {}
public function instantiateDefaultLimits(): void {}

// Right — plain words, longer is fine
$totalExposure = ...;
final class StopStaleIngestionRunAction {}
public function createDefaultLimits(): void {}

// Wrong — short but vague
$count = $bets->count();

// Right — long but exact
$openBetsCount = $bets->count();

// Wrong — "parked" is a picture the reader has to decode: parked where, and why?
$parkedGroupRows[] = [...$groupRow, 'name' => $group['id']];

// Right — longer, but it says plainly what the rows are, with no strong vocabulary needed
$groupRowsWithTemporaryNames[] = [...$groupRow, 'name' => $group['id']];
```
**Scope:** Every new or edited name — variables, classes, methods, functions. **Does NOT trigger
a project-wide rename.** Established repo vocabulary stays (`Resolve*Action`, `Derive*Action`,
`Upsert*Action` are house words now); match the surrounding file rather than fighting it. The rule
bites on names you are writing, not names you are reading. When a domain term is the clearest
word — `dividend`, `scratching`, `barrier`, `punter` — use it; the glossary exists for those.
**Source:** Bishal, session walk 2026-09-23, on
`BuildSportEventMarketsAction`'s `$marketId`. He states the senior flags this constantly.
The `$groupRowsWithTemporaryNames` example: Bishal, 2026-10-14, on
`MarketDisplayGroupRepository::replaceOrderedGroups()` — *"although the name is a bit longer, it
really simplifies the name, and it is very easy to understand. You don't need strong vocabulary for
this."*
**Conflicts with:** nothing. The repo's `coding-standards.md` says "naming reads like plain
English" and that instances carry the full class name — this extends it to say *simple* English,
and to cover class and method names too.
**Status:** CONFIRMED by Bishal, 2026-09-23.

### R005 — Never reuse a house word for a different job
**Rule:** Before reusing a word this codebase already uses (`prune`, `resolve`, `derive`, `upsert`,
`sync`, `settle`, `close`), check what it means everywhere else. If your use means something
different, pick another word — even a longer one. Grep the word first; if the existing uses share a
meaning and yours does not, that is the tell.
**Why:** R004 protects house vocabulary, and rightly — matching the surrounding file beats inventing
synonyms. But that protection assumes the word still means the same thing. A house word used for a
second job is worse than a merely clever name: a clever name makes the reader stop and look, while a
familiar one makes them assume they already know, and read on being wrong. The team reads these words
every day, which is exactly what makes a mismatched one dangerous.
**Wrong / Right:**
```php
// Wrong — `prune` means "delete old rows on a time cutoff" in 104 other places
// (catalog:search:prune, pruneNotSyncedSince, prune_after_minutes). This drops map
// entries that record nothing, whatever their age. Same word, different job.
private static function prune(array $info): array

// Right — says what it removes, and cannot be mistaken for the time-based cleanup
private static function removeMarketsWithNoState(array $info): array
```
**Scope:** Names you are writing or editing. Does NOT trigger a project-wide audit of existing house
words — and does NOT mean avoiding a house word whose meaning genuinely matches: `UpsertRunnerAction`
upserts, and should keep the name. The rule fires only on the mismatch. When two meanings are both
legitimate and both established, say so in the docblock rather than renaming half the codebase.
**Source:** Bishal, session walk 2026-09-24, on `SportMarketInfo::prune`. He asked for the rename
believing R004 covered it; R004's scope clause actually protects house words, so the rename needed
this separate reason. He confirmed it as a rule the same session.
**Conflicts with:** nothing, but it **narrows R004's scope clause** — "established repo vocabulary
stays" now holds only while the vocabulary means the same thing. Read the two together.
**Status:** CONFIRMED by Bishal, 2026-09-24.

### R006 — Never nest loops more than two deep
**Rule:** Two levels of loop is the maximum. A third is not allowed — extract the inner work into
its own class or method and call it from the second level.
**Why:** Bishal's words — *"A nested for loop should never be more than 2. 2 is the max."* Two
levels still read as one idea ("for each market, for each of its selections"). At three the reader
is holding three positions at once and has to work out which variable belongs to which level before
they can read the body at all. In practice the third level is also a signal: it usually means one
step of the work has no name yet, and giving it one removes the nesting as a side effect.
**Wrong / Right:**
```php
// Wrong — groups, then markets, then selections
foreach ($groups as $group) {
    foreach ($group->markets as $market) {
        foreach ($market->selections as $selection) {
            $rows[] = $this->buildRow($selection);
        }
    }
}

// Right — the inner level becomes an action with a name, and the loop that is left is two deep
foreach ($groups as $group) {
    foreach ($group->markets as $market) {
        $rows[] = ($this->buildSportMarketPayloadAction)($market);   // owns its own selection loop
    }
}
```
**Scope:** Loops you are writing or editing. **Does NOT trigger a project-wide audit** — an
existing three-deep loop is left alone until its file is being changed for another reason. Counts
nesting of loops only: a loop containing an `if` containing a loop is still two deep, and a loop
whose body calls a method that loops is one deep at each site, which is the point of the rule.
`array_map`/`collect()->map()` nested inside a `foreach` counts as a level — the shape is what
matters, not the keyword.
**Source:** Bishal, session walk 2026-09-25. NOT a senior-review rule — his own standard for his
codebase, like R003 and R005.
**Conflicts with:** nothing in the repo's `coding-standards.md`, which sets no nesting limit. The
inner work can go into its own class or a private method: since 2026-10-14 (`61d9e8ee9`) an Action
may hold private helpers, so it no longer has to become a new Action.
**Status:** CONFIRMED by Bishal, 2026-09-25. Cross-reference updated 2026-10-27.

### R007 — A map keyed by something says `GroupedBy`, not `By`
**Rule:** A variable holding a map whose value is a **list** — many rows bucketed under one key —
is named `$thingsGroupedByKey`, not `$thingsByKey`. Keep plain `$thingByKey` for a one-to-one
lookup (`$eventByUuid`, `$bookmakersByCode`).
**Why:** Bishal's words — *"I think it's a lot clearer."* `By` alone leaves the reader guessing
whether one value or many sit under each key, and the usual fix of pluralising the left-hand noun
fails on words that are already plural in form: `$oddsBySelection` reads as one price per selection
just as easily as fifty. `GroupedBy` states the multiplicity in the name instead of leaving it to
the docblock.
**Wrong / Right:**
```php
// Wrong — value is list<array{bookmaker, price, ...}>, but the name suggests one price
$oddsBySelection = $this->oddsRepository->getForEventGroupedBySelection($eventId);

// Right — says many-per-key, and matches the repository method already called GroupedBy
$bookmakerOddsGroupedBySelection = $this->oddsRepository->getForEventGroupedBySelection($eventId);
```
**Scope:** Names you are writing or editing, **both sides of a call** — rename the callee's
parameter in the same edit or you trade one mismatch for another. Does NOT trigger a sweep: `app/`
holds hundreds of existing `$xxxByYyy` names (`$runnersByUuid`, `$bookmakerOddsByRunner`,
`$selectionsBySaddleNumber`) and they stay until a file is touched for another reason.
**Source:** Bishal, session walk 2026-09-27, on `BuildSportEventMarketsAction::$oddsBySelection`.
Offered `$bookmakerOddsCellsBySelection` instead, on the grounds that `cell` is established house
vocabulary for one bookmaker's price and `Cells` carries the multiplicity while matching the
surrounding comments. He chose `GroupedBy` and made it the forward rule.
**Conflicts with:** the dominant existing form. Plain `$xxxByYyy` outnumbers `GroupedBy` in `app/`
by hundreds to zero at the time of writing, and `GroupedBy` existed only on two method names
(`getForEventGroupedBySelection`, `surfaceRoutesGroupedByModule`). New code therefore reads
differently from its neighbours until the convention spreads. Accepted deliberately.
**Status:** CONFIRMED by Bishal, 2026-09-27.


### R008 — Reach for the collection method before writing a `foreach`
**Rule:** Before hand-writing a loop over a Collection, check whether Laravel already has the
method: `groupBy`, `keyBy`, `map`, `filter`, `reject`, `partition`, `reduce`, `sum`, `pluck`,
`firstWhere`, `sortBy`, `unique`, `chunk`. Use it. A hand-rolled loop is the fallback, not the
default.
**Why:** Bishal's words — *"This saves us a lot of lines inside a class."* A bucketing loop with
its own accumulator array, `isset` seeding and index bookkeeping is 20 lines the reader has to
execute in their head to learn it was a `groupBy`. The method name states the intent at the top
of the line and the bookkeeping disappears.
**Wrong / Right:**
```php
// Wrong — 20 lines whose only job is to bucket rows by a key
$markets = [];

foreach ($selections as $selection) {
    $marketDefinitionId = (string) $selection->market_definition_id;

    if (! isset($markets[$marketDefinitionId])) {
        $markets[$marketDefinitionId] = ['definition' => $selection->marketDefinition, 'selections' => []];
    }

    $markets[$marketDefinitionId]['selections'][] = $selection;
}

// Right — the method names what is happening, and the tuple array is not needed at all
$selectionsGroupedByMarketDefinition = $this->selectionRepository
    ->getEventMarketSelections($eventId)
    ->groupBy('market_definition_id');
```
**Watch out:** `keyBy` is not `groupBy` — it keeps ONE row per key and silently discards the rest.
And `Model::query()->groupBy()` is SQL `GROUP BY`, a different method with the same name: it
collapses rows to one per group, so it cannot replace a loop that needs every row.
**Scope:** Code you are writing or editing. Keep the `foreach` when the chain would not actually be
shorter or clearer — a `map` callback that needs a multi-line body plus a `use (...)` clause buys
nothing. The rule is "check first and prefer the method", not "never write a loop".
**Source:** Bishal, session walk 2026-09-27, on `BuildSportEventMarketsAction`. Replacing the
bucketing loop with `groupBy` also folded the second loop into the first and deleted the
intermediate array — 40 lines to 21.
**Conflicts with:** nothing, and it **pairs with R006**. Where R006 caps nesting at two levels and
says extract the inner work, this one often removes the need to extract at all — a third level is
frequently a `groupBy` or a `filter` written out by hand. Reach for the method first; extract if
the method does not fit.
**Status:** CONFIRMED by Bishal, 2026-09-27.

### R009 — A class that belongs to one event domain lives in that domain's folder
**Rule:** Anything specific to **sports** goes in a `Sports/` subfolder of its layer; anything
specific to **racing** goes in a `Racing/` one. This covers Controllers, Requests, Resources, DTOs
and Actions alike — the layer folder holds only what is shared between the two domains.

```
Http/Controllers/Api/V1/Backoffice/Sports/SportFixtureController.php
Http/Requests/V1/Backoffice/Sports/UpdateSportEventOddsRequest.php
Http/Resources/V1/Backoffice/Sports/SportMarketClosureResource.php
DTOs/Sports/UpdateSportEventOddsDTO.php
Actions/Backoffice/Sports/UpdateSportEventOddsAction.php
```

**Why:** Bishal's words — *"whenever we are making a controller, a DTO, or request resources, we
should always have them in a separate sports folder… the same logic applies for racing as well."*
The two domains share a spine but almost no behaviour, and a flat layer folder mixes them so a
reader opening `DTOs/` has to read each class name to find out which half of the platform it serves.
The folder answers that before the file is opened.

**Wrong / Right:**
```
# Wrong — sits beside RacingEventDetailDTO, AbandonRacingEventDTO and the ingestion DTOs
app/Modules/Catalog/DTOs/UpdateSportEventOddsDTO.php

# Right — beside the other sports DTOs, and a `DTOs/Sports/` folder already existed
app/Modules/Catalog/DTOs/Sports/UpdateSportEventOddsDTO.php
```

**Racing is not there yet, and that is expected.** As of 2026-09-27 racing is still flat —
`RacingEventController`, `AbandonRacingEventRequest`, `RacingEventResource` and
`RacingEventDetailDTO` all sit at the top of their layer. The rule describes where racing is going,
not where it is. Do NOT sweep racing into `Racing/` as a side effect of a sports change: it touches
far more files, and the move is its own piece of work with its own review.

**Scope:** Code you are writing or editing. A new sports class goes straight into `Sports/`. A
racing class you are already editing may move into `Racing/`, but only when that is the task —
never as drive-by churn inside an unrelated diff. Moving a Controller also means checking
`ApiDocsServiceProvider` (its controller→tag map keys on the SHORT class name, so a move alone does
not break it — a rename does) and regenerating `routes-backoffice.md`.

**Source:** Bishal, session walk 2026-09-27, after ten sports files on the fixture-edit-and-liability
branch had landed outside `Sports/` — three Catalog DTOs beside an existing `DTOs/Sports/`, and six
Betting liability classes in a module that had no `Sports/` folder at all.
**Conflicts with:** the current tree, for racing only — see the paragraph above.
**Status:** CONFIRMED by Bishal, 2026-09-27.

### R010 — A variable holding a class instance is named after that class
**Rule:** Name it the class name in camelCase, in full. **For an interface, drop the `Interface`
suffix and keep everything else.** No shortening to a nearby word, no dropping the middle.

```
BuildSportMarketPayloadAction              →  $buildSportMarketPayloadAction
SelectionRepositoryInterface               →  $selectionRepository
BookmakerSelectionOddsRepositoryInterface  →  $bookmakerSelectionOddsRepository
SportEventScoreDTO                         →  $sportEventScoreDTO
```

**A DTO keeps its `DTO` suffix.** A variable, parameter or property holding a DTO is named after its
class in camelCase, `DTO` included: `SportMarketsIngestionContextDTO` →
`$sportMarketsIngestionContextDTO`. The suffix tells the reader at once that the value is a plain
carrier of other values, not a model to query or a service to call, and it stops the name colliding
with a model of the same stem (`$sportEvent` holds the model, `$sportEventScoreDTO` holds the score).

**Why:** Bishal's words — *"While renaming a class object, it should always use the same name as
the class name but in camel case […] For interfaces such as this case, we remove the interface
word from the end though."* The name then tells you the type without looking it up, and two
instances of different classes can never collide under one convenient short name. Dropping
`Interface` is right because the interface IS the type from the caller's side — the variable holds
whatever the container bound, and the word adds a wiring detail the reading code does not care
about.

**Wrong / Right:**
```php
// Wrong — shortened to a nearby word. Which odds? There are three odds repositories.
public function __construct(
    private BookmakerSelectionOddsRepositoryInterface $oddsRepository,
) {}

// Right — the class name, minus Interface
public function __construct(
    private BookmakerSelectionOddsRepositoryInterface $bookmakerSelectionOddsRepository,
) {}
```
```php
// Wrong — a DTO named like a plain value
public function __invoke(SportEventScoreDTO $sportEventScore, bool $isDrawOffered, string $sportCode): array

// Right — the class name in camelCase, DTO included
public function __invoke(SportEventScoreDTO $sportEventScoreDTO, bool $isDrawOffered, string $sportCode): array
```
**Scope:** Variables and promoted constructor properties holding a class or interface instance —
actions, repositories, resolvers, connectors. **Does NOT trigger a project-wide rename**; it
applies to declarations you write or edit. It does NOT cover variables holding *data* — a
`Selection` model in a loop is `$selection`, not `$selectionModel`, because there the class name
and the plain word are the same and the suffix adds nothing. **The exception is a DTO, which keeps
its suffix (above).** Existing DTO variables without it (`$sportLegContext`, `$cell`) change when
their file is touched for another reason. Where a class genuinely appears twice in one constructor,
the role goes in FRONT of the class name rather than replacing part of it. **A role in front is also
fine when it says which one, even if the class appears only once:** the Popular card's
`SportMarketGroupDTO` is `$popularSportMarketGroupDTO`. The role is added to the full class name,
never swapped in for part of it (`$popularMarketGroup` drops the class and the suffix).
**Source:** Bishal, session walk 2026-09-30, on `BuildSportEventMarketsAction`'s `$oddsRepository`.
DTO section: Bishal, 2026-10-27, on `$sportMarketsIngestionContextDTO`: *"we suffix it with the
"DTO" text. This is correct."* Role prefix on a single instance: Bishal, 2026-10-31, choosing
`$popularSportMarketGroupDTO` for `ResolvePopularMarketGroupAction`'s result.
**Conflicts with:** the repo's `coding-standards.md`, which says instances "carry the full class
name in camelCase incl. role suffix" and then gives `$depositRepository` as an example. That is
only correct when the class is `DepositRepository`; this rule is the precise form and the repo doc
should be updated to match.
**Status:** CONFIRMED by Bishal, 2026-09-30. DTO section CONFIRMED 2026-10-27. Role prefix on a
single instance CONFIRMED 2026-10-31.

### R011 — Read through the model, never `DB::table()`
**Rule:** A query goes through its Eloquent model and the relations that model declares. Do not
reach for `DB::table()` — not even inside a repository, which is the one place the gate allows it.
**Why:** Bishal's standing preference is plain Eloquent in repositories, and `DB::table()` throws
away everything the model already knows. Casts stop running, so a `decimal:2` price comes back
however the driver felt like returning it and every caller re-normalises by hand; `datetime` comes
back as a string and gets re-parsed. Declared relations go unused while the same join is written
out again by hand, so renaming a column breaks a string nobody greps for. And it bypasses the
`BelongsToTenant` global scope, which is harmless in the tenant-agnostic catalogue and a
cross-tenant data leak anywhere else — a method that is safe today is a copy-paste away from not
being.
**Wrong / Right:**
```php
// Wrong — hand-joins a relation the model already declares, and loses every cast
$rows = DB::table('bookmaker_selection_odds')
    ->join('bookmakers', 'bookmakers.id', '=', 'bookmaker_selection_odds.bookmaker_id')
    ->where('bookmaker_selection_odds.event_id', $eventId)
    ->get(['bookmakers.code', 'bookmaker_selection_odds.odds', 'bookmaker_selection_odds.scraped_at']);

foreach ($rows as $row) {
    $price = $this->normaliseOdds($row->odds);                              // cast lost
    $scrapedAt = CarbonImmutable::parse((string) $row->scraped_at);         // cast lost
}

// Right — the model, its relation, and the casts it already carries
$bookmakerSelectionOdds = BookmakerSelectionOdds::query()
    ->with('bookmaker')
    ->where('event_id', $eventId)
    ->get();

foreach ($bookmakerSelectionOdds as $selectionOdds) {
    $price = $selectionOdds->odds;                          // already numeric-string
    $scrapedAt = $selectionOdds->scraped_at;                // already a Carbon
}
```
**Scope:** Queries you are writing or editing, repositories included. **Does NOT trigger a
project-wide sweep** — Catalog alone holds 26 existing `DB::table()` calls across 6 repositories,
and those are left until their file is being changed for another reason. A `join()` on an *Eloquent*
builder is fine and is not what this rule bans: the ban is on starting from `DB::table()`. Every
other `DB` facade method — `DB::transaction()`, `DB::raw()` inside an Eloquent query — is untouched.
Where a genuine bulk operation makes hydrating models wasteful, say so in a comment and record it in
`decisions.md` rather than leaving the reader to guess.
**Source:** Bishal, session walk 2026-10-06, on `BookmakerSelectionOddsRepository::getForEventGroupedBySelection()`.
**Conflicts with:** nothing in the repo's `coding-standards.md`, and it **tightens** CLAUDE.md's
Repository Pattern rule. That rule bans `DB::table()` in actions, services, controllers and
commands; the custom PHPStan rule `NoDbTableOutsideRepositoriesRule` enforces exactly that line and
goes quiet inside a `Repositories` namespace. This rule closes that gap, so **a green CI run is not
evidence it is satisfied**.
**Status:** CONFIRMED by Bishal, 2026-10-06.

### R012 — Count the passes: keep loops at the minimum, inside a chain and across a flow
**Rule:** Loops stay at the minimum. That includes the ones inside the methods you chain, and the
ones in every other class the data passes through.
- **Inside a chain:** before replacing a `foreach`, count the passes over the data the chain will
  make. If the chain walks the data more times than the loop did, it is not a refactor, so keep the
  loop. Never chain links that undo each other (wrap then unwrap) or re-walk a collection a previous
  link just walked. **For bucketing rows into a map while shaping each row, use
  `mapToDictionary()`.** It groups and transforms in a single pass and hands back plain arrays.
- **Across a flow:** every loop must work something out. A loop that only **copies or wraps** data
  so the next step can read it should go. The loop that built the data hands it on in the shape the
  next step reads.

**Fewer loops is about reading first, speed second.** "It only costs 0.7 ms" is never a reason to
keep a loop.

**Do not measure performance to decide.** No timings, no `EXPLAIN ANALYZE` and no benchmark
script when you weigh a change like this. On a read of a few hundred rows the numbers are too small
and too noisy to decide anything, and they answer a question nobody asked. Count instead: the
loops, the passes, and the rows the code fetches only to throw away, de-duplicate or sort in PHP.
The version with fewer of those is the better one. It needs no timing to prove it.
**Why:** Bishal's words: *"we are always trying to keep the for loops and nested for loops as
minimal as possible."* And later, when Claude defended two loops because they were cheap: *"It's not
just about performance. It's about having fewer loops in our logic so that it is more
understandable."* Every loop is one more step the reader has to follow. They cannot tell from the
outside that a loop only moves data. They have to read it to find that out, and then remember that
it did nothing.

R008 says reach for the collection method. It does NOT say a chain is free. Every link is a loop
someone wrote, and the loop hides behind the method name: a chain reads as one line and runs as
five. A flow split across several classes hides its loops the same way. Each class looks fine by
itself, and the total only shows when you follow the data from start to end. On a markets tree,
every extra pass is also over every price on the board.

This rule exists because of two real failures. **The first, inside a chain:** asked to replace one `foreach` with a collection
method, Claude shipped a chain that walked the data **five times instead of once** and added a
level of nesting that R006 caps — then defended it as cleaner, because the loops were out of sight:

| Version | Nesting | Passes |
|---|---|---|
| the original `foreach` | 1 | **1** |
| `groupBy` + `map`(`map`→`filter`→`values`) | 2 | **5** |
| `mapToGroups` + `toArray` | 2, inside the framework | **4** |
| `mapToDictionary` + `all` | **0** | **1** |

**The second, across a flow:** asked whether the sports liability board's loops could be reduced,
Claude counted six loops across four classes. It found two that only move data, timed them at
0.7 ms out of a 400 ms board, and recommended keeping them because they were cheap. The timing
answered a question nobody had asked:

| # | Loop | What it works out |
|---|---|---|
| 1 | `BetRepository`: query rows → map keyed by selection | the lookup every later step reads |
| 2 | Grouping action: put selections into sets, add up each set's hold | the sets and their holds |
| 3 | Grouping action: wrap each set in a `SportSharedHoldSetDTO` | **nothing.** Same sets, new box |
| 4 | Main + per-set action: every selection's result, each set's worst | the results |
| 5 | Main action: `array_push($rows, ...$setLiability->rows)` | **nothing.** Same rows, one list instead of many |
| 6 | Resource: rows → JSON | the wire shape |

**How to tell a loop that only moves data:** ask *"what does this loop work out that did not exist
before it ran?"* If the answer is "nothing, the same data in a new shape", it should go. The one
shaping loop that belongs is the last one: the Resource turning the result into the wire shape.
Every step before that should hand on data the next step can read as it is.

**Know which links cost a pass.** `all()` is free — `return $this->items;`. `toArray()` is NOT: it
is `map(...)->all()`, and on a collection of collections each inner `toArray()` is a nested map.
`mapToGroups()` is `mapToDictionary()` plus a `map` that wraps every bucket in a Collection — so
`mapToGroups()->toArray()` wraps buckets only to unwrap them again, two passes spent reaching the
array `mapToDictionary()` already had. Read the method in `vendor/` when unsure; these are ten-line
methods. **A spread is a loop too.** `array_push($a, ...$b)`, `array_merge(...$lists)` and
`[...$a, ...$b]` copy every element, without the word `foreach` anywhere.
**Wrong / Right, inside a chain:**
```php
// Wrong — groupBy, then a map inside a map, then filter, then values: five passes, two deep
return $bookmakerSelectionOdds
    ->groupBy('selection_id')
    ->map(fn (EloquentCollection $oddsForSelection): array => $oddsForSelection
        ->map(fn (BookmakerSelectionOdds $odds): ?array => $this->toBookmakerPrice($odds))
        ->filter()
        ->values()
        ->all())
    ->all();

// Also wrong — mapToGroups wraps each bucket in a Collection, toArray unwraps it again
return $bookmakerSelectionOdds
    ->mapToGroups(fn (BookmakerSelectionOdds $odds): array => [
        (string) $odds->selection_id => $this->toBookmakerPrice($odds),
    ])
    ->toArray();

// Right — one pass: bucket by key and shape the payload in the same callback, then hand back the
// array it built. The per-row shape is its own named method, so the callback stays one line.
return $bookmakerSelectionOdds
    ->mapToDictionary(fn (BookmakerSelectionOdds $selectionOdds): array => [
        (string) $selectionOdds->selection_id => $this->toBookmakerPrice($selectionOdds),
    ])
    ->all();
```
**Wrong / Right, across a flow:**
```php
// Wrong: loop 1 builds the sets, then loop 2 walks them again only to put each one in a DTO
foreach ($selections as $selection) {
    $selectionsGroupedBySetKey[$sharedHoldSetKey][] = $selection;
    $holdBySetKey[$sharedHoldSetKey] = bcadd($holdBySetKey[$sharedHoldSetKey] ?? '0.00', $hold, 2);
}

foreach ($selectionsGroupedBySetKey as $sharedHoldSetKey => $setMembers) {
    $sharedHoldSets[] = new SportSharedHoldSetDTO($sharedHoldSetKey, $setMembers, $holdBySetKey[$sharedHoldSetKey]);
}

// Right: one loop. What it built is handed on as it is, and the next step reads a set's hold from
// the map beside it. (The DTO here is only an example. The point is that no loop runs to build it.)
foreach ($selections as $selection) {
    $selectionsGroupedBySetKey[$sharedHoldSetKey][] = $selection;
    $holdBySetKey[$sharedHoldSetKey] = bcadd($holdBySetKey[$sharedHoldSetKey] ?? '0.00', $hold, 2);
}

return new SportSharedHoldSetsDTO($selectionsGroupedBySetKey, $holdBySetKey);
```
**Push the drop into the query, not into another pass.** A `filter()` whose only job is to discard
rows is a whole extra walk; `whereHas()` / `where()` does it in SQL and the chain loses a link.
The same goes for removing duplicates and sorting: `distinct()` and `orderBy()` do it before the
rows reach PHP, so PHP fetches fewer rows and loses a pass.
**Scope:** Code you are writing or editing, and the flow it belongs to. **Does NOT trigger a
project-wide sweep.** `mapToDictionary` is public and stable but is not in Laravel's Collections
docs the way `mapToGroups` is, so say in a comment why it was chosen. A chain whose links each do
distinct work on one pass each is fine — the ban is on links that re-walk or undo one another. This
does NOT mean avoid collection methods: the right answer here was still a collection method, just
the one that costs one pass. Nor does it mean squeezing two loops that do different work into one
loop with a long body. Two short loops with clear jobs beat one loop doing three things. The target
is loops that work nothing out. When the logic needs two passes, both stay, and one comment says
why. For example, a set's hold must be complete before any of its results can be worked out.
**Source:** Bishal, session walk 2026-10-06, on
`BookmakerSelectionOddsRepository::getForEventGroupedBySelection()` — he asked twice whether a link
added a loop, and both times it had. Extended to whole flows in the session walk 2026-10-08, on
`CalculateSportEventLiabilityAction` and the two actions and the Resource it feeds. "Do not measure
performance": Bishal, 2026-10-28, after Claude timed `GetPointsGroupedByMarketDefinitionAction`
(5–37 ms, with `EXPLAIN` plans) and recommended leaving it. His words: *"don't measure performance.
It is very difficult to measure performance in such scenarios. Prioritize reducing the number of
loops."* Moving the sign, the duplicates, the sort and the id filter into the query then removed
four steps from the action and left one pass.
**Conflicts with:** nothing, and it **narrows R008**. R008 says prefer the collection method over a
hand-rolled loop; this says count its passes first and pick the one-pass method. Where no
collection method matches the pass count of the loop, R008's own scope clause already says keep the
loop. It also **serves R006**: a chain can exceed the two-level cap without a single `foreach` in
sight. The across-a-flow half was written while the repo still required every step of a multi-step
action to be its own Action class, and those class boundaries were where copy and wrap loops came
from: each step handed over its result in its own DTO, and the next step looped to unpack it. That
rule was dropped on 2026-10-14 (`61d9e8ee9`), so a step can now be a private method that hands its
result on as it is. Where a step is still its own class, choose the hand-over shape so the next step
reads it directly, instead of adding a loop at the boundary.
**Status:** CONFIRMED by Bishal, 2026-10-06. Across-a-flow half CONFIRMED 2026-10-08.
Cross-reference updated 2026-10-27. "Do not measure performance" CONFIRMED 2026-10-28.

### R013 — `array_values()` only where the keys are actually wrong
**Rule:** Reach for `array_values()` (and Collection's `->values()`) only when the keys are genuinely
wrong AND something downstream can tell. Two cases qualify: the array is about to be JSON-encoded
and its keys have gaps, or you want a map's values and mean to throw its keys away. Reindexing an
array that is already sequential does nothing, and **"PHPStan wants a `list`" is not a reason** —
widen the type to `array<T>` when nothing downstream needs a list.
**Why:** Bishal's words — *"you always seem to be using this array_values a lot."* It is a whole
pass over the data (R012) dressed up as a type cast, and it reads as if the keys mattered, so the
next person leaves it in because they cannot tell whether something depended on it. A call that
does nothing still costs a reader the time to work out that it does nothing.
**The one case that genuinely bites:** a gapped array encodes as a JSON **object**, not an array,
and the frontend's `.map()` then fails on it:
```php
json_encode(array_filter([1, 2, 3], fn (int $n): bool => $n !== 2));               // {"0":1,"2":3}
json_encode(array_values(array_filter([1, 2, 3], fn (int $n): bool => $n !== 2))); // [1,3]
```
So after `array_filter`/`array_unique` on something that becomes a JSON array, keep it. Everywhere
else, ask what breaks without it — if the answer is "nothing", delete it.

**In a Collection chain, leave `->values()` off.** `map()`, `filter()`, `intersect()`, `diff()`,
`unique()` and `sort()` keep the keys they were given, and almost nothing cares: a `foreach`, a
`whereIn()`, a spread (`[...$slugs]`), `array_diff()`, an `=== []` check and a resource collection
(which renumbers numeric keys itself before JSON) all work the same with gaps. Add `->values()` only
when the raw array is JSON-encoded without a resource, or when something reads it by position
(`$slugs[0]`). A `list<T>` on a DTO property or a parameter is **not** that reason — widen it to
`array<int, T>` instead of renumbering to fit it.
**Wrong / Right:**
```php
// Wrong — the Collection's groups are already sequential, and the callee only ever does
// `foreach ($selections as $selection)`. A pass per market to satisfy a `list<Selection>` docblock.
($this->buildSportMarketPayloadAction)($definition, array_values($marketSelections->all()), $odds);

// Right — hand the Collection through, and let the parameter say `Collection<int, Selection>`
($this->buildSportMarketPayloadAction)($definition, $marketSelections, $odds);

// Wrong — validated request input is already a list; this reindexes nothing
$statuses = array_values($this->filters['status']);

// Right — the keys were real and are being discarded on purpose
$runnerIds = array_values($this->resolvedRunnerMap);

// Right — array_unique leaves gaps and this is a `list` the query and the wire both read
return array_values(array_unique($expanded));
```
```php
// Wrong — $marketDefinitions came from a query, so its keys are already 0..n, and the only reader
// is a whereIn(). The ->values() renumbers nothing.
$everySlug = $marketDefinitions
    ->map(static fn (MarketDefinition $definition): string => (string) $definition->slug)
    ->values()
    ->all();

// Right
$everySlug = $marketDefinitions
    ->map(static fn (MarketDefinition $definition): string => (string) $definition->slug)
    ->all();

// Wrong — intersect() does leave gaps, but every reader loops, spreads or passes it to whereIn().
// The ->values() was only there to fit a `list<string>` DTO property.
$operatorGroupMarketDefinitionSlugs = $members->pluck('marketDefinition.slug')->intersect($pricedSlugs)->values()->all();

// Right — and the DTO property it fills says `array<int, string>`
$operatorGroupMarketDefinitionSlugs = $members->pluck('marketDefinition.slug')->intersect($pricedSlugs)->all();
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep** — `app/`
holds 132 `array_values()` and 74 `->values()` calls, and those stay until their file is being
changed for another reason. `->values()` on a Collection is the same call with the same test. Where
a `list<T>` really is required — a wire contract that must encode as a JSON array, or a reader that
takes an element by position — keep it and let the type say why. A DTO property typed `list<T>` is
not a requirement on its own: look at who reads it.
**Source:** Bishal, session walk 2026-10-06, on `BuildSportEventMarketsAction` passing
`array_values($marketSelections->all())` into `BuildSportMarketPayloadAction`. Collection-chain
extension: Bishal, 2026-10-15, on `ResolveSportEventMarketGroupsAction` and
`ResolveOthersMarketGroupAction` keeping `->values()` only to fit `SportMarketGroupDTO`'s
`list<string>` — *"lets remove values if the behaviour does not change"* and *"in such situations,
while using collection classes, lets not use values()."*
**Conflicts with:** nothing, and it **serves R012** — every needless `array_values()` is one more
pass over the data — and **R003**, which already says a line that cannot change the outcome does
not belong.
**Status:** CONFIRMED by Bishal, 2026-10-06. Collection-chain extension CONFIRMED 2026-10-15.

### R014 — A name that says only the shape must carry its subject
**Rule:** A bare `$slug`, `$id`, `$code`, `$name`, `$type`, `$status`, `$key`, `$date`, `$count`,
`$value`, `$data` or `$result` names the SHAPE of the value and not the thing it belongs to. Give
it its subject: `$marketDefinitionSlug`, `$eventId`, `$sportCode`, `$betStatus`. The test is one
question — **could this name belong to more than one thing in this codebase?** If yes, qualify it.
**Why:** Bishal, on `SetSportMarketClosedAction`'s `$slug` — *"I think it should be named as
marketDefinitionSlug."* The shape alone reads fine while you hold the whole method in your head and
badly a month later. In this codebase `slug` belongs to `market_definitions`, `competitions` and
`sports`; `code` belongs to `bookmakers`, `sports` and products; `status` belongs to races, sports
fixtures, bets and selections. A reader who meets a bare one has to trace the call to learn which,
and a writer who meets one can pass the wrong thing and have it type-check perfectly, because both
are `string`.
**Wrong / Right:**
```php
// Wrong — slug of what? market_definitions, competitions and sports all have one
public function __invoke(string $eventId, string $slug, bool $closed): array
{
    $next = SportMarketInfo::withClosure($marketInfo, $slug, $closed, Date::now());
}

// Right — the name carries its subject, and the route parameter matches so Laravel still binds
Route::put('/fixtures/{fixture}/markets/{marketDefinitionSlug}/closed', ...);

public function __invoke(string $eventId, string $marketDefinitionSlug, bool $closed): array
{
    $next = SportMarketInfo::withClosure($marketInfo, $marketDefinitionSlug, $closed, Date::now());
}
```
**The JSON key is NOT a variable.** The response still sends `'slug' => $marketDefinitionSlug`.
A published field name is a contract with the frontend, and the read side of the same feature
already serves `slug` on every market — renaming one side alone breaks the screen and makes the two
disagree. This rule is about PHP names, never about a wire key or a column name.
**Scope:** Parameters, properties, route parameters and any variable that outlives a few lines —
anything crossing a boundary, where the reader cannot see the subject without going to look.
A local whose subject is plain on the same line stays short: `foreach ($selections as $selection)`,
and `foreach ($info as $slug => $entry)` inside a class that holds nothing but market info. **Does
NOT trigger a project-wide rename** — it bites on names you are writing or editing. When a method
deals with exactly one entity end to end and says so in its name, the shorter form can be the
clearer one; judge it by whether a reader could guess wrong.
**Source:** Bishal, session walk 2026-10-07, on `SetSportMarketClosedAction`'s `$slug` — renamed
through the route parameter, the controller, the action, the request and `SportMarketInfo`, 35
occurrences, with the wire key deliberately left alone.
**Conflicts with:** nothing, and it **sharpens R004**. R004 says a name must be exact and warns
against shortening to a nearby concept (`$marketId` for a market_definition_id); this names the
other half of the same failure — a name that is not short for anything, just missing its subject.
It is the scalar counterpart of R010, which does the same job for a variable holding a class
instance.
**Status:** CONFIRMED by Bishal, 2026-10-07.

### R015 — A sports match is an Event, never a Fixture
**Rule:** In sports code the thing is an **Event**. Say Event in class names, method names,
variable names, docblocks and prose: `SportEventController`, `$sportEventId`, "the event's
markets". Do not introduce `Fixture` as a second word for it.
**Why:** Bishal — *"we have a lot of occurrences where we are using the word Fixture instead of
Event for sports."* The codebase already decided: the model is `SportEvent`, the tables are
`events` + `sport_events`, racing's twin is `RaceEvent`, and the Catalog module doc states that
`competition` and `event` are used end to end, aligned with the odds platform's own naming. Against
all of that, `Fixture` is one thing with two names — a reader meeting both has to work out whether
they are the same, and they always are. It also splits every grep in half.
**Wrong / Right:**
```php
// Wrong — a second word for SportEvent
final class SportFixtureController { public function markets(string $fixture) {} }
public function findFixture(string $fixtureId): ?Event {}
/** The fixture's markets tree. */

// Right — the word the model, the tables and the odds platform all use
final class SportEventController { public function markets(string $sportEventId) {} }
public function findEvent(string $eventId): ?Event {}
/** The event's markets tree. */
```
**Two exceptions, both real.**

**1. A test fixture is a different word.** `MarketFixture`, `RaceFixture`, `ZeptoFixtures` in
`tests/Helpers/` mean sample data, not a sports match. The rule does not reach them, and renaming
them would be the actual mistake.

**2. A published URL path and route name are a contract.** They are what the dashboard calls and
what its generated client is built from, so changing one is a coordinated change across both repos
with a deprecation window, not a sweep — the same line R014 draws around the `slug` JSON key. That
is how the sports URLs moved: `/api/v1/sports/fixtures/{sportEventId}` became
`/api/v1/sports/events/{...}`, route names included, in one planned change on 2026-10-13
(`f963bd4be`). **But the route PARAMETER is not part of that contract:** `/events/{sportEventId}`
produces the identical URL to `/events/{event}`, because the placeholder name is only what Laravel
binds the controller argument by. Rename the parameter freely.
**Scope:** Names and prose you are writing or editing. **Does NOT trigger a project-wide rename.**
`app/` held roughly 160 uses of the word when this rule was written; after the 2026-10-13 rename,
one is left. When a whole class is being renamed anyway, take the word with it; when you are
editing two lines in a file full of `fixture`, match the file and leave the sweep for its own
ticket. A comment that is explaining a leftover mismatch is allowed to say the word.
**Source:** Bishal, session walk 2026-10-07, after the `$marketDefinitionSlug` rename surfaced the
same shape of problem one level up.
**Conflicts with:** nothing, and it is the domain-word case of **R005** (never reuse a house word
for a different job) read from the other side: here one job has two words rather than one word
having two jobs. The URL carve-out matches **R014**'s treatment of published field names.
**Status:** CONFIRMED by Bishal, 2026-10-07. URL example and count updated 2026-10-27.

### R016 — A boolean carries a prefix, and the prefix says which kind it is
**Rule:** Every boolean — variable, parameter, property, method — starts with a prefix, and the
prefix is chosen to match what the boolean MEANS:

| Prefix | Means | Example |
|---|---|---|
| `is` / `has` / `was` | a fact about current state | `$isSuspended`, `$hasOdds`, `$wasSettled` |
| `shouldBe` / `should` | the state being asked for | `$shouldBeClosed`, `$shouldRetry` |
| `can` / `may` | permission or capability | `$canReopen`, `$mayBet` |
| `will` | a decision already taken about what happens next | `$willRefund` |

A bare adjective — `$closed`, `$active`, `$suspended`, `$fresh`, `$enabled`, `$scratched` — is not
enough, because it does not say whether it is reporting or instructing.
**Why:** Bishal — *"using proper prefixes like isClosed, shouldBeClosed and other proper prefixes
must always be applied to a boolean variable."* The prefix is not decoration: `is` and `shouldBe`
are the difference between a question and a command, and the two live side by side in this code.
Picking the wrong prefix is worse than no prefix, because it reads as correct.
**Wrong / Right — the case this came from.** `SportMarketInfo` holds both meanings two lines apart:
```php
// Already taken, and it is a real question about current state
public static function isClosed(array $info, string $marketDefinitionSlug): bool

// Wrong — a bare adjective; the reader cannot tell it is an instruction
public static function withClosure(array $info, string $slug, bool $closed, CarbonInterface $at)

// ALSO wrong — `$isClosed` would put the question and the command under one word in one class
public static function withClosure(array $info, string $slug, bool $isClosed, CarbonInterface $at)

// Right — the prefix says this is the state being asked for, and reopening reads correctly too
public static function withClosure(array $info, string $slug, bool $shouldBeClosed, CarbonInterface $at)
```
The same applied one layer up: a FormRequest's `isClosed()` read as "is the market closed" while it
returned the operator's requested state. It is `shouldBeClosed()` now.
**A prefix is for booleans, and only booleans.** The same walk found `$closed` holding a LIST of
closed slugs. An adjective on a non-boolean is its own trap — it reads as a flag and holds an
array, so the fix is not a prefix but a name that says what is in it:
```php
$closed = [];                       // Wrong — reads as a flag, holds a list
$closedSlugs = [];                  // Right — R014: the name carries its subject
```
**Scope:** Booleans you are writing or editing, including method names that return one. **Does NOT
trigger a project-wide rename** — `app/` already carries bare `$scratched`, `$enabled` and `$fresh`
alongside `$isActive`, `$isSuspended`, `$isFresh` and `$isFinal`, and those stay until their file is
being changed for another reason. Match the surrounding file when editing two lines in an old one.
A published wire field is not a variable: the request body stays `closed`, exactly as R014 leaves
the `slug` JSON key alone.
**Source:** Bishal, session walk 2026-10-07, on `SetSportMarketClosedAction`'s `$closed` — he asked
whether it should be `$isClosed`, and the answer was that `isClosed` was already a real predicate
in the same class, so the parameter needed a different prefix rather than that one.
**Conflicts with:** nothing. It pairs with **R005** (never reuse a house word for a different job) —
the reason `$isClosed` was rejected here — and with **R014**, which handles the non-boolean half of
the same walk.
**Status:** CONFIRMED by Bishal, 2026-10-07.

### R017 — A method that returns a value is named for the value, not for an action
**Rule:** If a method's job is to hand something back, name it after what comes back:
`placeholdersFor()`, `sportLiabilityBetTypes()`, `statusCommaSeparated()`. Save the imperative verb
for a method that actually DOES the thing — `applyBetOutcome()`, `selectStat()`, `upsertOdds()`.
A verb on a value-returner promises work the method never performs.
**Why:** Bishal, on `BetRepository::bindPlaceholders()` — *"is this name correct?"* It was not. The
method returns the string `?,?,?` and binds nothing; the bindings travel separately, as the second
argument to `selectRaw`. A reader meeting `bindPlaceholders($countedBetTypes)` reasonably expects the
binding to be done, then has to work out why the same array is passed again alongside. The name
pointed at the wrong half of the mechanism.
**The code usually tells you first.** One call site already read:
```php
$placeholders = self::bindPlaceholders($sportCodes);
```
When the caller has to rename the result to say what it is, the method is misnamed. That assignment
is the cheapest review signal there is — look for it.
**Wrong / Right:**
```php
// Wrong — an imperative verb on something that only builds a string
private static function bindPlaceholders(array $values): string

'bets.bet_type IN ('.self::bindPlaceholders($countedBetTypes).')'

// Right — named for what it hands back, and it reads at the call site
private static function placeholdersFor(array $values): string

'bets.bet_type IN ('.self::placeholdersFor($countedBetTypes).')'
```
**Scope:** Methods you are writing or editing, private helpers included. **Does NOT trigger a
project-wide rename.** House verb prefixes that are already established vocabulary stay —
`Resolve*Action`, `Derive*Action`, `Build*Action`, `Upsert*Action` name classes whose whole job is
that verb, and an Action's `__invoke()` is a verb by construction. A getter does not need a `get`
prefix to satisfy this; `sportLiabilityBetTypes()` is better than `getSportLiabilityBetTypes()`.
The test is only this: does the name claim work the method does not do?
**Source:** Bishal, session walk 2026-10-08, on `BetRepository::bindPlaceholders()` — renamed to
`placeholdersFor()`, three call sites, all private to that class.
**Conflicts with:** nothing. It is the method-name counterpart of **R016** (a boolean's prefix must
match what the boolean means) and of **R014** (a name must carry its subject): all three are the
same failure — a name describing the wrong side of what the thing is.
**Status:** CONFIRMED by Bishal, 2026-10-08.

### R018 — Work through a Collection, not PHP's array functions
**Rule:** Use `collect()` and the Collection API in place of `array_map`, `array_filter`,
`array_column`, `array_merge`, `array_unique`, `array_diff`, `array_intersect`, `array_keys`,
`array_flip`, `array_slice` and the rest of the `array_*` family. Each one has a Collection method
that reads better: `map`, `filter`, `pluck`, `merge`/`concat`, `unique`, `diff`, `intersect`,
`keys`, `flip`, `slice`.

Three things that come with it:

1. **Never wrap something that is already a Collection.** An Eloquent read hands one back already,
   so `collect($selections->all())` unwraps it only to wrap it again. Call the method on what you
   were given.
2. **Count the passes anyway (R012).** Switching vocabulary is not permission to add passes. Four
   chained links are four loops however neat the line looks, so prefer the single-pass method —
   `mapToDictionary()`, `mapWithKeys()`, `reduce()` — over a chain that reaches the same place in
   four.
3. **End with `->all()` where the signature says `array`.** This rule changes how the work is done,
   not what a method returns. Do not start handing Collections out of methods typed `array`, and
   `->values()` still answers to R013.

**Why:** Bishal — *"instead of using the PHP methods such as `array_column`, `array_filter`,
`array_map` etc., always use Laravel's Collection class with the `collect` method instead."* Two
reasons it matters beyond taste. **Reading order:** stacked native calls run inside-out, so the
reader starts in the middle and works outward, while a chain reads left to right in the order the
work happens. **One vocabulary:** the native family is not internally consistent — `array_map`
takes the callback first and `array_filter` takes the array first, `array_filter` preserves keys
and `array_map` reindexes — so every call needs its own recall. Collection methods take the
callback in one place and document their key behaviour once.

**Wrong / Right:**
```php
// Wrong — three native calls, read from the inside out, with a splat holding them together
$claimedSlugs = array_merge(...array_filter(array_column($configuredMarketGroups, 'market_slugs')));

// Right — same number of passes, read in the order it happens
$claimedSlugs = collect($configuredMarketGroups)->pluck('market_slugs')->filter()->flatten()->all();
```
```php
// Wrong — unwraps a Collection so it can wrap it again
$slugs = collect($selections->all())->map(static fn (Selection $selection): string => $selection->name)->all();

// Right — it was already a Collection
$slugs = $selections->map(static fn (Selection $selection): string => $selection->name)->all();
```
```php
// Wrong — the vocabulary is right and the pass count is not: group, then walk each group again
$oddsGroupedBySelection = collect($rows)->groupBy('selection_id')->map(fn (Collection $group): array => $group->map(...)->all())->all();

// Right — one pass, because mapToDictionary groups and shapes together (R012)
$oddsGroupedBySelection = collect($rows)->mapToDictionary(fn (object $row): array => [$row->selection_id => $this->cell($row)])->all();
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep** — `app/`
holds roughly 198 `array_map`, 149 `array_values`, 87 `array_filter` and 26 `array_column` calls
today, and they stay until their file is being changed for another reason. Three things are not
collection pipelines and are untouched: a single-value check (`array_key_exists()`,
`array_is_list()`), building an array literal or spreading one (`[...$a, ...$b]`), and
`array_values()` where R013 says it genuinely belongs.
**Source:** Bishal, session walk 2026-10-14.
**Conflicts with:** nothing, and it **widens R008**. R008 says reach for the collection method
before hand-writing a `foreach`; this says the same about the native array functions, which are
loops too — they just hide it behind a function name. It is **governed by R012**: where a chain
would walk the data more times than the native calls did, R012 wins and the single-pass method is
the answer, not a longer chain.
**Status:** CONFIRMED by Bishal, 2026-10-14.

### R019 — Bind the model in the route; prove you cannot before taking an id
**Rule:** A controller action takes the model, not its id. `show(SportEvent $sportEvent)`, never
`show(string $sportEventId)` followed by a lookup. Before you accept a scalar, open the thing that
does the lookup and say which of the three blockers below applies — "an Action already fetches it"
is not one of them.
**Why:** Bishal, on `SportEventController::show()` — *"can't we just route model bind the model
instead of getting it from the ShowSportEventAction class?"* The same controller already bound on
the next method down: `getMarkets(SportEvent $sportEvent)`. One class, two shapes, and nothing in
the code said why. An id plus a lookup also costs the 404 twice over — route binding already
returns one, and the manual path has to build its own `ModelNotFoundException` to match.
**The three things that genuinely block it.** Read the repository method the Action calls and check
for these, in this order:
```php
public function findEvent(string $eventId): ?Event
{
    return Event::query()
        ->whereKey($eventId)
        ->whereHas('sportEvent')      // 1. a surface filter
        ->with(self::EVENT_RELATIONS) // 2. eager loads
        ->first();
}
```
1. **A surface or scope filter.** Here a racing event must 404 on the sports surface. That is NOT a
   blocker — it is usually a sign you are binding the wrong model. Bind the CHILD (`SportEvent`) and
   the filter comes free: a racing event has no `sport_events` row, so there is nothing to bind and
   it 404s by construction. Cleaner than `whereHas`, and it is what `getMarkets` already does.
2. **Eager loads.** `Model::preventLazyLoading()` is on outside production, so a bound-but-unloaded
   model throws the moment a Resource reaches a relation — in dev and test, not prod, which is the
   worst way to find out. Binding gives you no loads, so they need a home: a `Route::bind` callback,
   or the Resource loading them. **Do not** override `resolveRouteBinding()` on the model for this:
   the model is bound on other routes too, and one screen's loads should not ride along on all of them.
3. **A key that is not the route key.** The write may need a parent id (`$sportEvent->event_id`)
   rather than the bound row's own. That is a traversal, not a blocker — the bound model carries it.
**Wrong / Right:**
```php
// Wrong — an id, a lookup, and a hand-rolled 404 that binding would have given free
public function show(string $sportEventId, ShowSportEventAction $action): JsonResponse
{
    $event = ($action)($sportEventId);

    return ApiResponse::success(new SportEventDetailResource($event));
}

// Right — the child binds, so the wrong-surface 404 needs no `whereHas` at all
public function show(SportEvent $sportEvent): JsonResponse
{
    return ApiResponse::success(new SportEventDetailResource($sportEvent->event));
}
```
**Scope:** Controller actions you are writing or editing. **Does NOT trigger a project-wide sweep** —
an existing scalar-id action converts when it is touched for another reason, the same way **R001**
converts an invokable controller. Two actions on one controller disagreeing is the tell worth acting
on; a consistent older controller can wait. The Action itself usually survives the change with its
lookup removed, or disappears when the lookup was all it did.
**Source:** Bishal, session walk 2026-10-14, on `SportEventController::show()` beside its own
`getMarkets()`.
**Conflicts with:** nothing, and it sharpens `app/Core/CLAUDE.md`'s *"always bind models, never
`int $id` + manual `find()`"*. That rule bans the obvious shape; this one covers the shape that
hides behind an Action, and names what to check before concluding binding is impossible.
**Status:** CONFIRMED by Bishal, 2026-10-14.

### R020 — A comment inside a method must earn its place: short, and never a repeat
**Rule:** Inside a method body, write a comment only when the code would mislead a reader without
it. Keep it to one or two lines, and say *why*, not *what*. Before writing one, ask: **would a
careful reader get this wrong, or "fix" it, without this comment?** If not, leave it out. If the
answer is already in a docblock (the class's own, or the class being called), leave it out.

Earns a comment:
- a line that looks pointless and would be deleted: a sort, a guard, a reindex
- a rule that comes from outside the code: the law, the odds platform's behaviour, two writers
  racing each other
- the cases R011 and R012 already ask for

Never goes in a comment:
- what the class docblock, or the docblock of the class being called, already says
- what the names already say. Fix the name instead (R004).
- history: "used to", "on stage", "when it ports", "until X existed"
- measurements, byte counts, timings
- the options you did not pick, beyond one line naming the obvious one a reader would reach for

Those go in the commit message, the PR description, `decisions.md` or an ADR.

**Do not match the amount of commenting in the file you are in.** A file full of long comments is
the problem this rule fixes, not the pattern to follow.

**One exception: a Resource's `toArray()`.** Scramble turns a `//` comment above a key into that
field's description in the published API docs. Keep one short sentence about what the field means
to the client, and drop the story of how it works inside. Deleting it outright removes API
documentation.

Keep that method's docblock to `@return array<string, mixed>`, never a full `array{…}` shape. When
Scramble finds a shape, it can use it in place of reading the code, and then every `//` field
description in the method is dropped from the API docs. The shape is also a second copy of the code.
Keep the one line, though: PHPStan level 8 fails an `array` return type that does not say what it
holds.
```php
// Wrong — the API docs show this shape and lose every `//` description in the method
/**
 * @return array{id: string, name: string, resolved_at: string|null}
 */
public function toArray(Request $request): array

// Right
/**
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
```

**Class docblocks.** A class docblock opens with one sentence saying what the class does, then holds
only the rules a reader needs that the code cannot show. Aim for 10 lines or fewer. Going over is the
sign that something belongs somewhere else. The "never goes in" list applies here too, plus:
- nothing the module doc or the module's `CLAUDE.md` already says. Point to it instead.
- no counts of live data ("999 markets", "27 events"). They go stale as the data changes.
- nothing about what the class does NOT do, unless a reader would reasonably expect it to
- no known gaps or future work. Those go in `known-issues.md` if they affect production, otherwise
  nowhere.
- nothing the signature or the code already shows (what it returns, which class shapes the output)

A long business explanation (the wagering rules, a worked example) belongs in the module doc, in
business words. A fixed fact from outside the code (the law, the odds platform's protocol) can stay,
as one sentence. The same applies to the prose in a method's docblock.

**Why:** Bishal's words: *"Are these really necessary because they are making the class longer."*
- A long comment block costs the reader before the code does. `FinaliseSportEventAction` has more
  comment than logic.
- Comments go stale and nothing catches them. `SportMarketSelectionResource` still says a class is
  "on stage" and will arrive "when it ports", long after it landed on main.
- The cost R004 names for hard words applies to hard paragraphs too.
- Most of these were written by Claude: 21 of the 23 commits that wrote the six examples. Claude
  writes the reasoning it worked through into the code, then copies that amount of commenting into
  the next change.

**Wrong / Right:**
```php
// Wrong: the class docblock already says "Settling CLOSES the market. There is no
// 'close it first' precondition", and this says it again at the line
// No OTHER status precondition, and deliberately not "the market must be closed first".
// Nobody may still be betting into a market being settled, and settling now guarantees that
// itself: the write below stamps `closed_at` alongside the outcome, so the market shuts as
// part of being settled rather than in a separate act beforehand. ...
throw_if(...);

// Right: said once, in the docblock
throw_if(...);
```
```php
// Wrong: the story SportSelectionRole's own docblock already tells
// Same order the event list publishes this market in. Without it the identical
// soccer market reads home/draw/away on the card and draw/home/away on the page
// the card opens, because the query returns whatever the insert order was.
->sortBy(static fn (array $row): int => SportSelectionRole::rank($row['role']))

// Right: the method name says what it does, and its docblock says why
->sortBy(static fn (array $row): int => SportSelectionRole::rank($row['role']))
```
```php
// Right: one line, and it stops someone deleting a call that looks pointless
// sortBy keeps the old keys; reindex so the selections encode as a JSON array, not an object.
->values()
```
**Scope:** `//` comments inside method bodies, class docblocks, and the prose in method docblocks,
that you are writing or editing.
- **Does NOT trigger a project-wide sweep.** `app/` has about 590 blocks of three or more comment
  lines inside methods (338 in Catalog). They are trimmed only in files Bishal names, or in files
  being changed for another reason.
- When trimming, a fact written down nowhere else moves into the class docblock as one sentence. It
  is not deleted.

**Source:** Bishal, session walk 2026-10-27, on the return statement in `BuildSportMarketAction`.
It had three comment blocks over `id`, `is_h2h_market` and `sortBy()`: two repeated a docblock, and
one covered for the vague variable name `$market`. NOT a senior-review rule — his own standard for
his codebase. Class docblock section: same session — *"We can't have the class doc blocks being too
long as well."* 117 of the 235 sports classes had a class docblock over 10 lines; the longest,
`ResolveLevelScoreOutcomeAction`, ran 49, much of it repeating Betting's `docs/sports-settlement.md`.
`toArray()` docblock: Bishal, session walk 2026-10-28, on `SportEventDetailResource`. Its 24-line
shape hid all 11 field descriptions from the API docs, and PHPStan passed without it. Applied to the
11 sports Resources the same day.
**Conflicts with:** nothing.
- The "reason comment at the site" exceptions in the repo's `coding-standards.md` are exactly the
  kind of comment this rule keeps.
- It pairs with **R003** (a comment does not excuse redundant code) and **R004** (simple words: a
  hard paragraph costs what a hard word does).
- The "say so in a comment" cases in R011 and R012 are allowed under this rule, kept to one or two
  lines.

**Status:** CONFIRMED by Bishal, 2026-10-27. Class docblock section CONFIRMED 2026-10-27.
`toArray()` docblock CONFIRMED 2026-10-28.

<!--
R021–R026 come from reading every refactor commit Bishal and Surya made between 2026-08-27 and
2026-10-27 (232 commits), keeping the habits that recur, and Bishal confirming each one.
-->

### R021 — Delete what nothing calls
**Rule:** Remove any method, enum case, error code, column, parameter or commented-out "future
mode" that no production code uses. A method that only tests call counts as unused. When a method
loses its last caller outside its class, make it private again. Code for a caller that may come
later arrives in the same change as that caller.
**Why:** Commit `d71b15927`: *"Removed because nothing on this branch calls them… They come back
with those callers when ported."* Commit `1cb7f5684`: *"a column with no reader rots."* Unused code
still looks like a supported path. The next reader keeps it working, tests it and builds on it, and a
column nobody reads is one nobody notices going wrong.
**Wrong / Right:**
```php
// Wrong — nothing on this branch calls these; they were kept for a later port
public static function closedSlugs(array $info): array
public static function withClosures(array $info, array $closedSlugs, CarbonInterface $closedAt): array

// Right — deleted. They come back in the change that adds their caller.
```
**Scope:** Code you are writing or editing, and the branch you are on. **Does NOT trigger a
project-wide sweep.** A repository interface method counts callers in every module, not just its
own. A test helper under `tests/` is not covered.
**Source:** 18 refactor commits (Bishal 9, Surya 9), e.g. `d71b15927`, `a36554c86`, `e04da76`,
`1cb7f5684`. Confirmed by Bishal, 2026-10-27.
**Conflicts with:** the repo's `coding-standards.md`, which says "a catalogued code with no emitter
is fine". Commit `3d65077af` removed exactly such codes, and this rule sides with it, so that sentence
is out of date. It **widens R003**, which covers a guard that cannot fire; this covers whole methods,
cases and columns.
**Status:** CONFIRMED by Bishal, 2026-10-27.

### R022 — No pass-through classes
**Rule:** If a method's whole body is one call to another class, delete it and make that call where
it was used. This covers an Action whose `__invoke()` only calls one repository method, a repository
method that re-declares one it already inherits, and a getter that only wraps a property or one
built-in function. Do not add a layer that has one caller and works nothing out.
**Why:** Commit `49a9ac71e`: *"The list, create and delete actions only called the repository, so
the controller calls the repository and the three actions are gone."* Commit `3d65077af`, on a getter
around `array_keys()`: *"so it hid nothing."* A pass-through costs a file, a constructor argument and
a name to learn, and gives nothing back.
**Wrong / Right:**
```php
// Wrong — CreateBenefitTargetsAction's whole body is one repository call
($this->createBenefitTargetsAction)($version, $scope, $targets);

// Right
$this->benefitTargetRepository->createMany($version, $scope, $targets);
```
```php
// Wrong — the interface re-declares a lookup BaseRepository already gives every repository
public function findForEvent(string $eventId): ?SportEvent;

// Right — callers use the inherited find()
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep.** An Action
that works something out around the call (a guard, a transaction, an event, a second step) is not a
pass-through and stays.
**Source:** 11 refactor commits (Bishal 5, Surya 6), e.g. `49a9ac71e`, `45ccc2e`, `885bc48fd`,
`ba0aa33a`. Confirmed by Bishal, 2026-10-27.
**Conflicts with:** nothing. It fits the repo's 2026-10-14 change (`61d9e8ee9`) that dropped "each
step of a multi-step action is its own Action class".
**Status:** CONFIRMED by Bishal, 2026-10-27.

### R023 — One owner per rule, inside a module too
**Rule:** Before writing a label map, an allowed-values list, a set of statuses, a reason string or a
near-copy of a class, grep for it. If it exists, call it. If you are about to write the second copy,
move both to one owner in the same change: an enum method, a constant, a `Support` class, a shared
base class, or one DTO that reads a stored array's keys. **Stop when sharing would need a switch on
the kind:** two kinds that only look alike stay apart.
**Why:** Commit `a2afb325e`, on two WebSocket daemons: *"held the same lifecycle twice, kept in step
only by docblocks pointing at each other. They had already drifted."* Two copies of one rule always
drift; the only question is when someone notices. Commit `837c45fd` gives the stopping point:
*"sharing would need a switch."*
**Wrong / Right:**
```php
// Wrong — a set of statuses written out by hand in a query
->whereIn('status', [BetStatus::ACCEPTED->value, BetStatus::PARTIALLY_ACCEPTED->value])

// Right — the enum owns the set
->whereIn('status', BetStatus::settleableCases())
```
```php
// Wrong — a stored array's key picked inline, so every reader spells the key again
$dividendBoostTerms = $bet->reward_terms['dividend_boost'] ?? null;

// Right — one DTO reads the keys
$dividendBoost = DividendBoostDTO::fromRewardTerms($bet->reward_terms);
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep.**
**Source:** about 23 refactor commits, mostly Surya, e.g. `2566aa060`, `a2afb325e`, `29661643c`,
`9ad5dc2e`, `837c45fd`. Confirmed by Bishal, 2026-10-27.
**Conflicts with:** nothing. It **widens** the repo's Record-at-discovery rule, which covers copies
across modules only, to copies inside one module. It also **widens R002** (derived data belongs on
the enum) from controllers to queries and validation.
**Status:** CONFIRMED by Bishal, 2026-10-27.

### R024 — The repository owns eager loads
**Rule:** An Action, service or controller never calls `->load()`, `->loadMissing()`,
`setRelation()` or `->fresh([...])` with relations. The repository method loads what its callers
read, and its name says so (`findForBackofficeResponse`, `lockWithVersionsInGrantOrder`). When a
related row is already loaded, read it from the relation instead of looking it up again by id.
**Why:** Commit `5818f9708`: *"so the staff response's eager loads have one owner in the repository."*
Commit `e8e160750`: *"The second read is now an eager-loaded relation on the first."* A relation list
spread across actions drifts from what the response reads, and a lookup by id for a row already in
memory is a query for nothing.
**Wrong / Right:**
```php
// Wrong — the action picks the relations itself
$acceptedBet = $bet->fresh(['legs.selections.runner', 'legs.selections.selection', 'settlements.walletTransaction']);

// Right — the repository owns them
$acceptedBet = $this->betRepository->findForBackofficeResponse($bet->id);
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep.** A `fresh()`
with no relations, to re-read a row's own columns, is not an eager load and is not covered.
**Source:** 9 refactor commits (Surya 7, Bishal 2), e.g. `5818f9708`, `b4bb4974`, `e8e160750`.
Confirmed by Bishal, 2026-10-27.
**Conflicts with:** nothing. It **widens** the repo's Repository Pattern rule, which bans a
controller chaining `->with()`, to every class outside the repository. It pairs with **R011**.
**Status:** CONFIRMED by Bishal, 2026-10-27.

### R025 — A Resource only maps fields; a display rule lives in a Support label
**Rule:** A Resource's `toArray()` reads fields and calls the owner of each rule. A rule that only
decides how a value looks in a response (a price shown as "TBD", the balance after a bet, an event's
display name) lives in a static `Support/{Thing}Label` class with one method per response key, or in
the enum's `label()`. Never in an Action and DTO that only a Resource calls, and never resolved inside
the Resource with `resolve(...Action::class)`. An Action returns data (models or DTOs), never a
resolved Resource or arrays already in the response's shape; the controller turns data into JSON.
**Why:** Commit `440c8fc72`: *"The three actions only fed HTTP resources, so they are now static
label classes in Betting/Support."* Commit `8a9eb542e`: *"The JSON shape is the response's job, so
it belongs in the HTTP layer."* Actions are for business work. A static label is also easy to share:
Wallet's transaction list calls the same `BetOddsLabel` as the bet list, so both screens agree.
**Wrong / Right:**
```php
// Wrong — the Resource resolves an Action whose only job is to feed it
$betPrices = resolve(ResolveBetOddsAction::class)($this->resource);
'requested_odds' => $betPrices->requestedOdds,

// Right — a static label, one method per response key
'requested_odds' => BetOddsLabel::requestedOdds($this->resource),
```
```php
// Wrong — inside an Action
$marketPayloads = SportMarketResource::collection($markets)->resolve();

// Right — the Action returns list<SportMarketGroupMarketsDTO>; the controller shapes it
return ApiResponse::success(['groups' => SportMarketGroupResource::collection($marketGroups)->resolve()]);
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep:** six Resources
on main still `resolve()` an Action and stay until touched. This rule is about where display rules
live; it does not decide whether a Resource may read a repository for a figure it shows.
**Source:** 9 refactor commits (Surya 7, Bishal 2), e.g. `440c8fc72`, `2ee16a153`, `8a9eb542e`,
`e8e160750`. Confirmed by Bishal, 2026-10-27.
**Conflicts with:** an earlier working note that a Resource resolves its own Actions (the
`DepositLimitStateResource` shape). This rule replaces it. It fits **R012**, which already says the
Resource is the one step that shapes the response.
**Status:** CONFIRMED by Bishal, 2026-10-27.

### R026 — The FormRequest owns the input
**Rule:** Reshaping and checking request input happen on the FormRequest. A reshape is a named
method on the request (`priceBySelectionId()`); a check is a rule, `withValidator`, `distinct` or
`requiredIf`/`prohibitedIf`. The Action takes the validated input, or that method's result, as it
is. No DTO whose only job is to copy `validated()`, and no input check inside the Action. `rules()`
never reads the database itself. A check that needs the database goes in one of two places:
- **A check on one field, with its error on that field:** a `ValidationRule` class in that field's
  rules, in the module's `Rules/` folder. It reads the database in `validate()`, never in its
  constructor. Put `nullable` and `bail` on the field, so Laravel skips the check for a null value
  and for a value that already failed. The class does not repeat those guards.
- **A check across several fields or a whole list, or one that writes its error on another
  field:** an invokable rule class in the same `Rules/` folder, returned from the request's
  `after()`. It runs after validation and skips a field that already failed its own rules.

**Both kinds live in the module's one `Rules/` folder**, grouped by area (`Rules/Sports/`); the
class's shape says which kind it is. Rewards' `Http/Requests/Rules/` is the older layout and stays
until it is edited for another reason.

Scramble calls `rules()` on a new request with no route. So a field rule that needs the bound
model takes it as nullable and skips when it is missing.

A check that only reads another field's value, with no database, can still be a field rule: the
request passes that value in through the constructor, since `rules()` may read raw input, just not
the database. Use `after()` instead when the check must wait for other fields to pass first, has no
field to sit on (a route parameter), or must run when its field is null. A uniqueness check inside
a list is the built-in `distinct` rule, not a class. A check with no database read that fits in a
few lines and has one caller stays a closure in that field's rules, not a class: a class is for
logic worth naming or reusing, or a check that reads the database.
**Why:** Commit `fbb5e3d52`: *"validated() already drops every key the request has no rule for, so
the action takes the validated input as is."* Commit `13e1196d3`: the DTOs each *"only turned its
request's `selections` list into a map, so that job is now a method on the request."* And
`decisions.md`: *"`rules()` must not read the database. Scramble calls it with no tenant to read
under."*
**Wrong / Right:**
```php
// Wrong — a DTO whose only job is reshaping the request
($updateSportEventOddsAction)($sportEvent, UpdateSportEventOddsDTO::fromRequest($request));

// Right — the request owns the reshape
($updateSportEventOddsAction)($sportEvent, $request->priceBySelectionId());
```
```php
// Wrong — a one-field check in after(), with its own null and already-failed guards
public function after(EventRepositoryInterface $eventRepository): array
{
    return [new OnlyOutrightsHaveFullyPaidWinners($sportEvent, $eventRepository)];
}

// Right — on the field it checks; nullable and bail do the guarding
'num_fully_paid_winners' => [
    'sometimes', 'nullable', 'bail', 'integer', 'min:1', 'max:3',
    new OnlyOutrightsHaveFullyPaidWinnersRule($sportEvent instanceof SportEvent ? $sportEvent : null),
],
```
**Scope:** Code you are writing or editing. **Does NOT trigger a project-wide sweep.** A DTO that
carries data into another module or a queued job is not "only copying `validated()`" and stays.
**Source:** 11 refactor commits (Bishal 9, Surya 2), e.g. `fbb5e3d52`, `13e1196d3`, `272c20b0d`,
`9eae237`. Confirmed by Bishal, 2026-10-27. The one-field split: Bishal, 2026-10-28, moving
`UpdateSportEventRequest`'s outright-only check out of `after()` onto its field. Rewards' target
checks stay in `after()` for the reasons `decisions.md` gives: they read the whole list once, and
one writes its error on `minimum_runner_count`. Field rules that read another field's value: Bishal,
2026-10-28, on the sports requests' last `withValidator` checks (settle, client event list, price
blending), which became field rules or `distinct`. The three that read the database stayed in
`after()`, each for one of the reasons above. The closure line: Bishal, same day, folding the
dead-heat and one-page-list checks back into their requests: *"These two seem to have very small
logic inside them. I think we are better off putting this inside the request class."* One `Rules/`
folder: Bishal, 2026-11-24, on Catalog's sports checks split across `Rules/Sports/` and
`Http/Requests/Rules/Sports/`: *"Its confusing that there are two Rules folder."*
**Conflicts with:** the repo's `.claude/docs/explanation/api-conventions.md` "Controller Pattern",
which still shows `PlaceBetDTO::fromRequest`. That doc is out of date under this rule.
**Status:** CONFIRMED by Bishal, 2026-10-27. One-field `ValidationRule` split CONFIRMED 2026-10-28.
Field rules reading another field's value CONFIRMED 2026-10-28. Small one-caller checks as
closures CONFIRMED 2026-10-28. One `Rules/` folder for both kinds CONFIRMED 2026-11-24.

### R027 — An Action that takes four or more parameters takes a DTO instead
**Rule:** When an Action's `__invoke()` would take four or more parameters, put the values into one
DTO. The model the Action works on (often bound in the route) may stay its own parameter, beside the
DTO. This is for **Action classes only**: an ordinary method, a private helper, a repository method
or a constructor keeps plain parameters. When the values come from a request, the FormRequest
builds the DTO (R026), and the DTO has no `fromRequest()`.
**Why:** Bishal's words: *"if an action class takes 4 or more than 4 parameters, use dto instead …
only for action classes, not for normal methods."* A long list of parameters of the same type can be
passed in the wrong order and still type-check. `FinaliseSportEventAction` took four ints in a row
(home, away, home final, away final), so swapping two at a call site would have settled bets on the
wrong score with no error. Named DTO fields make every value say what it is at every call site.
**Wrong / Right:**
```php
// Wrong — six values after the event, four of them ints in a row
public function __invoke(
    SportEvent $sportEvent,
    int $homeScore,
    int $awayScore,
    ?int $homeScoreFinal = null,
    ?int $awayScoreFinal = null,
    bool $shouldVoidLinesAndTotals = false,
    ?SportDeclaredResult $declaredResult = null,
): void

// Right — the event, plus one DTO the request builds
public function __invoke(SportEvent $sportEvent, FinaliseSportEventDTO $finaliseSportEventDTO): void

($finaliseSportEventAction)($sportEvent, $request->toFinaliseSportEventDTO());
```
**Scope:** Actions you are writing or editing. **Does NOT trigger a project-wide sweep:** 105 of the
738 Actions take four or more parameters today (10 in sports), and each changes when its file is
touched for another reason. Three or fewer parameters stay plain: a DTO for two values is a layer
that works nothing out (R022).
**Source:** Bishal, session walk 2026-10-27, after `FinaliseSportEventAction`'s six values became
`FinaliseSportEventDTO` (`5064f669a`). NOT a senior-review rule — his own standard for his codebase.
**Conflicts with:** nothing. It pairs with **R026** (the FormRequest builds the DTO) and **R022**
(no layer that works nothing out).
**Status:** CONFIRMED by Bishal, 2026-10-27.

<!-- Rules R003+ are added as Bishal walks files from real review sessions. -->
