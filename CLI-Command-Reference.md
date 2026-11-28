# CLI command reference

This standalone page contains the root `cdkit-cli help` synopsis and the complete command inventories for the game-program and editor endpoints. The root synopsis and tool schemas are snapshots; run `cdkit-cli --help` and each command's `--help` in your installed build for the exact current syntax.

Most resource changes accept `--project <dir>` and write into that project. Commands that install/uninstall mods, repair installed game files, or start the game can affect external paths; inspect each command's help before using it. For workflow examples see [Command line](Command-Line).

## Complete command list

```text
cdkit-cli - CDKit command line

  cdkit-cli info                         groups in 0.papgt and their state
  cdkit-cli recipes [search] [--recipe <key>] [--station <key>] [--item <result key>] [--limit N] [--json]
        [--lang eng] [--project <dir>] [--game <dir>]  native multichangeinfo recipes, ingredients, quantities, tool types and drop results
  cdkit-cli recipes create --from <key> --internal <name> --name <text> --project <dir> [--station key] [--knowledge key] [--craft-tag text] [--description text] [--complete-description text]
  cdkit-cli recipes edit <key> --project <dir> [--name text] [--station key] [--knowledge key] [--craft-tag text] [--description text] [--complete-description text] [--blocked 0|1] [--consume-type n]
        [--replace-materials --material kind:key:count[:coupon[:enchant]]] [--replace-groups --group key:count[:enchant]]
        [--replace-results --drop-set key] [--replace-additional-results --additional-drop-set key] [--replace-conditions --condition conditioninfo-key]
        [--set field=value] [--replace-list field@N --list-entry-hex HEX]   advanced native scalar/list fields; UI: Edit all recipe fields
  cdkit-cli pets [search] [--show key] [--json] [--project dir] | pets edit <character-key> --project dir --set field=value [list edits]
        eligible friendly/hirable pet characters; edits accept any native field, and list edits use --list-add/--list-remove
  cdkit-cli mounts [search] [--classes] [--show key] [--json] [--project dir] | mounts edit <character-key> --project dir --set field=value
        | mounts class-edit <vehicleinfo-key> --project dir --set field=value   rideable characters and vehicle classes
  cdkit-cli romance [search] [--table characterinfo|characterinfo.dlc_<tag>] [--project dir] [--json] [--limit N]
        | romance edit <character-key> 0|1 --project dir [--table characterinfo|characterinfo.dlc_<tag>]   character romance eligibility
  cdkit-cli ls [substring] [-l] [--limit N]
  cdkit-cli dlc info|summary [--tag dlc_01] | ls [substring] [--overrides|--all] [-l] [--limit N]
        | tables [substring] [--dlc-only] [-v] | join [substring] [-v]   the downloadable content (dlc/<tag>/): its
        groups, files (new / overriding the base game), every table and misc cache read, its tables' keys against
        the base tables' (join); --dlc dlc_01,dlc_02 selects DLCs for read views; --no-dlc leaves them out
  cdkit-cli extract <path|substring> <out-dir> [--prefix] [--plain]   --plain: textures as ordinary DDS files
  cdkit-cli dump <path> [-o file] [--types] [--names]   reflection/PARC -> JSON (--names: the values with an
        enum name or a known field meaning, TSV: chunk, path, value, name, meaning), .paloc -> TSV, .pabgb -> records
  cdkit-cli level-flags <level> [--proxy 0|1] [--min-range 0|1] [--loadable 0|1] -o <file>   streaming flags of a level
  cdkit-cli verify [--sample N] [--every N] [--trace] [--timing]   read-only self test against the installed game
  cdkit-cli check <project dir>... [--file <game-path>=<local-file> ...] [--game <dir>]   combine project and custom-file sources
        simulate the merged install, run supported file and build checks, inspect project packages; others are skipped
  cdkit-cli dev capture [--pid n | --title part] -o <file.jpg|.png> [--crop x,y,w,h] [--max px] [--quality 1-100]   a picture of a window from outside its process; no selector: the game
  cdkit-cli dev input (--pid n | --title part) [--keys "Esc Ctrl+R"] [--scancode 0x22] [--hold-ms 60] [--mod-gap-ms 15] [--mouse-move x,y] [--click left|right|middle|x1|x2] [--at x,y] [--wheel n] [--repeat n] [--gap-ms 150] [--no-focus]   real input from outside: it takes the foreground and the mouse
  cdkit-cli dev cold-start [--runs n] [--timeout-sec s] [--plugins a,b]   a cold start of what is installed, as a player starts it, on the player's saves: stops at the title
  cdkit-cli dev crash [--since-ms N] [--no-context] [--exe-archive <folder>] [--sigs <file>]   the newest crash dump, read: exception, module, function, events, logs, verdict
  cdkit-cli dev plugin-log <name> [--list] [--run last|last-user|last-dev|N] [--grep re] [--tail N] [--out file]   a bin64 log split into runs, tagged session or play
  cdkit-cli dev timeline [--around t] [--seconds N] [--from t] [--to t] [--source s ...] [--grep re] [--actor id] [--cid key] [--tail N] [--file f ...]   every log of a window, ordered
  cdkit-cli dev stamp start|stop|status   record when each new line reaches the bin64 logs
  cdkit-cli dev restore   undo every journaled change of the dev tools (saves and game files back, byte for byte); refuses while the game runs
  cdkit-cli dev store-gc [--delete]   list, or delete, the kept file copies no record can ask for
  cdkit-cli game-log list [--dir <log folder>] [--limit N] | read [file|latest] [--tail N] [--errors-only]
        | follow [file|latest] [--from-start] [--errors-only] [--poll ms]   list, read or follow Launcher logs
  cdkit-cli formats <path> | --check [ext ...] [--every N]   the small formats (.pampg .imp .seqmt .pars .pasound
        .spline ...; docs/formats/minor.md): one file described / every game file read and written back
  cdkit-cli xml <path> | --check [family ...] [--every N] [--notes]   the XML families (_fractureconfig.xml, .sockets.xml,
        .animset.xml, .hkt.xml, .paccd_xml, .material, .mi, .pami, .pac_xml ...; docs/formats/xml.md): one file described /
        every game file read, a no-op edit of each editable value checked to keep the bytes
  cdkit-cli xml materials [search] [--limit N]   find material/dist classes by name
  cdkit-cli ui dump <game path | file.uibinary> | check [-v]   the compiled UI panels (ui/bin__/*.uibinary,
        docs/formats/uibinary.md): one document as a readable tree / every game file parsed and written back
  cdkit-cli ui compile <panel.html|.thtml> <out dir> [--path <filename>] [--project <dir>] [--templates markup|binary]
        the view's two .uibinary files from its markup (--path: the filename uigameconfig.xml writes; --project: its
        files over the game's) | ui compile-check [-v]   every game view compiled from its markup vs its binaries
  cdkit-cli xml fracture <cfg> <node> <field>=<v> .. | socket <file> list | set|add|remove .. | animset <file> set|add|remove|suffix|default ..
        socket set|add accepts --at x,y,z --rot x,y,z,w or --rot-deg x,y,z; --root clears Parent to attach at model root
        | material <.pami|.pac_xml> <primitive> <parameter> <value> [--type T] | material-class <file> <primitive> <class> [--look N|-1]
        | cloth <pbd/material/..xml> <param>=<v> ..   (--project <dir> | -o <file>) writes into the project or file
        cloth settings are shared by every model using that simulation material
  cdkit-cli formats pampg-clear <level .pampg> --at x,z --radius m | seqmt-grid <.seqmt> --size CxR
        (--project <dir> | -o <file>)   far-LOD trees around a spot taken out / a flip-book table re-gridded
  cdkit-cli formats spline-edit <.spline|.spline2d> set <curve> <point> <field> <value> | insert|remove <curve> <point>
        (--project <dir> | -o <file>)   a spline point's value, a point copied behind itself or removed (in place)
  cdkit-cli formats far-trees --at x,z [--range m] [--radius m] | far-trees-clear --at x,z --radius m --project <dir>
        the far-LOD trees of the levels around a spot (each proxy file, the trees by model with their impostor box) /
        those within the radius out of every file (the editor's Far trees layer and "Remove far trees here")
  cdkit-cli formats pamhc-rebuild [--project <dir> | -o <file>]   modelpropertyheadercollection.pamhc rebuilt from
        every .pac_xml's random looks (UseRandomIndex; the project's copies first), compared with the game's
  cdkit-cli combat <.paatt|.paproj|.papr|.pacpmt|.paprojdesc> | --check [ext ...] | chart <.paac>   attack info,
        projectiles, character proxies, animation constraints (docs/formats/ai.md "Frame events"); --check also
        resolves every attack / projectile event of every action chart; chart: a package's events per clip
  cdkit-cli combat tuning <.paac> [--project <dir>] | fields   a package's attacks per clip with damage / stagger
        skill and level, hit arc, impulse level, attack names / the named attack, projectile, slot and shot fields
  cdkit-cli combat proxy <.pab|.pabc> <field>=<v> .. | attack <.paatt> <record|0xkey> <field>|+0x<off>=<v> ..
        | shot <.paproj> <record|0xkey> <n>=<v> .. [--shots] | projectile <.paproj> <record|0xkey>
        <field>|<slot>.<field>=<v> .. | constraint <.papr> <node> <controller#>
        weight <target#> <v> | expression <text>   (--project <dir> | -o <file>)   value edits
  cdkit-cli action-chart <package> | --check [--every N]   an action package's states, clips and branches; --check:
        every package takes an added state and transition with its old links unchanged (docs/formats/ai.md)
  cdkit-cli action-chart <package> add-state <name> --like <state> --clip <animation> [--duration s] [--keep]
        | add-transition <from> <to> [--like <branch>] | remove-transition <state> <n>   (--project <dir> | -o <file>)
  cdkit-cli action-chart <package> clip <n> animation|reference|duration <value> | speed <rate> | prefix <from> <to>
        | import <clips.tsv> (--project <dir> | -o <file>) | export <clips.tsv>   the editor's clip table edits
  cdkit-cli action-chart common [--check] | on-hit <character key|g<group>> <n> skill=k level=n damage=0|1
        ai-event=<name|#hash> | detect <n> distance=<m> reaction=<name>   the commonactioninfo packages: on-hit
        events, attack detection, must actions, always-on projectiles (--project <dir> | -o <file>)
  cdkit-cli game-check [--repair reinstall|remove]   0.papgt and the pack indexes against what CDKit installs wrote
        (a game update replacing one alone); --repair writes the game folder: mods back, or taken out cleanly
  cdkit-cli game-update [<project dir> ...] [--recent] [--check] [--accept] [--json]   the installed game build against
        the recorded baseline (exe, Steam build, 0.papgt); --check runs every build-dependent self-check (minutes),
        project dirs / --recent (the editor's recent projects): their game files the update changed; --accept
        records the installed build as the new baseline (docs/GAME_UPDATES.md). Exit 3: changed, 1: a check broke
  cdkit-cli pack <source-dir> <group-dir> [--no-compress] [--encrypt]
  cdkit-cli project new <dir> <name> <group> | status <dir> | build <dir> | install <dir> | uninstall <dir>
        | export-cdpkg <dir> <file.cdpkg> | publish <dir> [--out <dir>] [--no-zip] [--screenshots <a.png;b.jpg>]
        publish: <group>-<version>.cdpkg with README, screenshots and the game build, and a ZIP for mod sites
        install / uninstall switch the project on / off as a mod source in the load order (bin64\CDKit\loadorder.txt);
        cdkit.asi builds it at the next game start
  cdkit-cli mods [list] | add <dir|file.cdpkg> [--off] | remove|enable|disable <entry> | move <entry> <pos> | sort
        | import <file.cdpkg|file.zip> [--off] | update <entry> <file> | revert <entry|group> [<previous file>]
        | info <entry|file> | uninstall <entry> | conflicts | choose <conflict id> <mod key|default>
        | check [--json] [--verbose] | deploy [--no-checks] [--force] | undeploy | overlay [<game path> ...]
        the list order is the priority (1 = wins); new sources go to the end; sort resets it to name order
        import: a shared mod checked and kept in CDKit's mod library; one of a group already listed is updated,
        the replaced package kept (last 3) for revert
        the load order of cdkit.asi's file redirect: several mods merged into one build in bin64\CDKit,
        conflicts listed with who wins; the game's pack and index files stay unchanged (docs/ASI.md)
        overlay: what cdkit.asi serves per path from the last build; for each game path given, mod or game file
        check: the game's data-load rules over the merged tables (node radii, operation keys, shared gimmicks, ally,
        stacked spawn stages, clone hygiene; docs/modding/load-checks.md), exit 3 on an error; deploy runs them too
  cdkit-cli dmm detect [--dmm <DMM folder>] [--vault <dir>] [--dmm-group <g,g>] [--files]   what DMM (Definitive Mod
        Manager) changes in the game: its groups, the game groups it rewrote, the tables and texts among them
  cdkit-cli dmm import <DMM folder | game | pack group folder | folder> <project dir> [--name <name>] [--group <g>]
        [--base <dir>] [--full-tables] [--update] [--vault <dir>] [--dmm-group <g,g>]   the mod set as a CDKit project:
        other files as full copies, data tables as row patches (row-raw / add-row) and string tables as text
        patches against the game, so rows and texts a game update adds stay; --base: the vanilla files an older
        snapshot was made against; --full-tables keeps whole copies (docs/modding/dmm-import.md)
  cdkit-cli dmm check <project dir>   after a game update: overrides the update changed, patched rows and fields it
        changed too, new keys it took (exit code 3 when there is something to look at)
  cdkit-cli soundlog on|off|status | show [log] [--keys [--window ms]] [--summary] [--filter text] [--all] [--limit N]
        cdkit.asi's sound event log: which Wwise events the game posts and the keys pressed, read with names;
        --keys: the events in the window after each key press (docs/ASI.md "Sound event log")
  cdkit-cli audio-library list [--category all|voice|effect|music|other] [--lang code] [--filter text] [--limit N] [--json] [--project dir]
  cdkit-cli audio-library play <target> [--project dir]
  cdkit-cli audio-library export <target>... --out dir [--format mp3|original] [--project dir] [--manifest tsv]
  cdkit-cli audio-library replace <target>=<audio-file>... --project dir [--manifest tsv]
        voice WEMs, sound effects, background music and unclassified loose media; bank targets use bank-path#media-id; list prints TSV or JSON rows
  cdkit-cli branding <dir> [show] | set <slot> <file> | clear <slot> | credit on|off | name|description|url|author|version <text>
        own start screens: slots splash, studio, middleware, title-in, title-loop, title-out (H.264 .mp4),
        loading-logo, loading-background, portal (images), title-music, loading-music, entry-voice (WAV, encoded to PTADPCM);
        the build writes them (docs/formats/ui.md, docs/formats/audio.md)
  cdkit-cli branding <dir> voice-cut <seconds>   keep only the start of the portal voice (0 = all), faded out
  cdkit-cli branding probe <file.mp4>      codec, size and length of a clip
  cdkit-cli branding original <slot> [-o file]   the game's own content of a slot (what the editor plays back)
  cdkit-cli play --level <path>[;..] | --sectors x,z[;..] [--spawn x,y,z[,yaw]] [--project <dir>] [--out <dir>]
        play mode request for the World Builder plugin: only these levels; --project is installed first (docs/PLAYMODE.md)
        [--no-children] [--no-isolate] [--no-install] [--install-dir <dir>]   without --out it writes
        <game>/bin64/cdmodkit/playmode.json and installs --project into the game unless --no-install
  cdkit-cli play --uninstall --project <dir>   what the editor does after play mode when asked to
  cdkit-cli play --stop                  leave a running play mode (the plugin's HTTP API)
  cdkit-cli table [name] [--lang ger] [--limit N] [--weapons]   data tables (items, characters, factions, ...); --summary: every table's name, rows, schema class
        iteminfo --weapons lists rows whose equip type is a weapon; table iteminfo --row <key> opens one row
  cdkit-cli table <name> --row <key> [--row <key> ...] | --check      rows decoded by their schema (data/schemas) / all rows
        | --csv <file> [--sep ,|;|tab] [--members] | --typical | --check-lists [--every N]   CSV export (cdkit-cli table-import reads it back),
        the table's typical row, the variable-length lists of every row
        | --members [--open]   which struct members below the fields are named (--open: fields with unnamed ones)
        | --dump   research: every value and tag leaf of every row as TSV (row, field, op, scope, member, size, value)
        [--project <dir> | --dir <dir>]  the mod's table (patches applied / files written with -o); --diff against the game
        [--no-dlc]   read-only inspection defaults to merging selected DLC rows; --no-dlc shows the physical base table
  cdkit-cli condition <text> [--type N] [--strict] [--project <dir>] | --list [--q s] [--limit N] [--json]
        | --search <text> [--limit N] [--json] | --check [--check-all] | --elemental-states
        compile a condition expression to conditioninfo bytes / list or search the parsed conditions of conditioninfo
        (--strict refuses text the game's parser would silently drop; --check re-encodes every row)
  cdkit-cli quest [key | internal name] [--lang ger] [--all] [--project <dir>] [--dlc dlc_01[,dlc_02]] [--no-dlc]   a quest's chain, objectives, dialogue, rewards
        | --givers | --unplaced [--list]   who you talk to per quest / quests the world does not place
  cdkit-cli quest voice export <quest> -o <script.tsv> [--lang eng] [--project <dir>] [--dlc dlc_01[,dlc_02]] [--no-dlc]
  cdkit-cli quest voice replace <quest> <line-key> <audio-file> --project <dir> [--lang eng]
        export dialogue and recording paths; replace the selected voice from WEM or audio (8 voice language codes)
  cdkit-cli quest-edit <quest key> show | name|desc <text> | memo <text> | repeatable 0|1 | chapter <group> --project <dir>
        translations <table> <row> <field> | translate <table> <row> <field> <lang>=<text> ...
        objective-add [--from <mission>] [--after <mission>] [--name <text>] | objective-remove|objective-start <mission>
        objective-new <name> <game event> [--target <expr>] [--param <expr>] [--count N] [--desc <text>] (a plain objective)
        objective-move <mission> up|down | objective <mission> name|desc|log|optional|limit <value>
        link-add|link-remove <from> <to> | link-start <from> <to> 0|1 | giver <mission> <character> | next-add|next-remove <quest> | next-close <quest> 0|1
        join <objective> 0|1 (the objectives leading there wait for each other: CompleteMission conditions)
        reward-add <mission> item|knowledge|reputation|affinity <key> <min> [<max>] [--chance %]
        reward-set <mission> <drop set> <entry> <target> <min> <max> [--chance %] | reward-remove <mission> <drop set> <entry>
        condition <n> <text> (n from show) | line-add <first line key> <text>   [--lang eng] [--all-langs]
        dialog-lists | dialog-choice-add <list> <at|end> <input> <label> [<next-name|-> <failed-name|->]
        dialog-subselect-add <list> <at|end> <name> <source quest> <source list> <source entry>
        dialog-list-set <list> <entry> <member> <value> | dialog-list-remove <list> <entry>
        list indexes and nested field names come from dialog-lists; copied sub-selects keep the source flow and reward
        objective-type <mission> <template mission> | scene-new <name> --template <stage> [--owner <mission>]
        [--line "text" ...] (a new scene of the quest: stage + copied scene + initial lines)
        | scene-lines <stage> --line "text" ... (append lines to a scene of the project)
        | stage-add <template stage> --name <text> [--owner <mission>]
        chart <stage> [show] | set <path> <value> | remove <path> | add-state <name> [--like <state>] | add-branch <state>
        <target> [--ui <panel>,<command> | --timeline-end | --condition <text>] [--stage <key> --stage-state <state>]
        | add-call <state> <list> <type> | add-value <name> Int32|Bool [initial] (the chart of a stage-add copy)
        stage-remove <stage> | faction <faction|0> | start-at-once | start-condition <text> | category <n> [--stages]
        step-display <step> <sibling|0> | line-text <questdialog key> <text> | goal <mission> <game event> [--target] [--param] [--count]
        check (the designer's checks: lines without localstringinfo row, talk steps without a conversation ...)
        delete (a quest the project added) | duplicate [--title <text>] (a copy named <internal>_Copy)
        talk-add <step> <character> <opening line> <line> [<line> ...] (a new conversation that completes the step)
        marker <step> none | point <x> <y> <z> | stage <stage> | giver <character> [--no-path] (its map marker)
        step-add <objective> <name> [--after <step>] [--event N --target --param --count] | step-remove <step>
        step-move <step> up|down (its place in its objective's chain of steps)
        trigger <mission> [--from <mission>] [--at x,y,z] [--size <m>] (a trigger area: copied, placed)
        picture image|icon <png/jpg> | faction-new <faction page row> <name> [--desc <text>] [--picture <png/jpg>]
  cdkit-cli quest-check [--project <dir>]   the designer's checks on every quest, counted per finding
  cdkit-cli save [<save.save>] [--all] [--records]   a game save checked read-only: container, field grammar, rebuild
  cdkit-cli save [<save.save>] [--all] --edit-check   the save editor's scalar edit and list insert / remove on a
        real save in memory, rebuilt into a temp file and read back (the save itself is only read)
  cdkit-cli minigame [<name|key>] | <name|key> fee <copper> --project <dir>   the mini games: fee, rewards, opponents
        per round (tier = the level of their Passive_MiniGame_* skill), conditions; the fee as the game writes it
  cdkit-cli save fields <save> [text] | set <save> <block> <field> <value> | duplicate|remove <save> <block> <list field>
        <item> -o <copy.save>   the save editor's raw edits, written to a copy (never over the save)
  cdkit-cli quest-markers [--limit N]   the map markers (missioninfo _uiDesc) of every mission row, by kind and target
  cdkit-cli quest-goals [--limit N] [--plain] [--search <text>] [--json]   the goal of every mission row as
        the quest designer reads it, per game event (--search filters the rows, --json prints the matching goals as
        JSON; --plain: only the copy template)
  cdkit-cli quest-new <template quest> --name Quest_<Mod>_<Name> [--title <text>] [--previous <quest>|template] [--empty] --project <dir>
  cdkit-cli quest-giver <spec.json> --project <dir> [--lang eng] [--check]   a quest started by talking to an NPC: the NPC,
        its place, the quest with its talk, objectives, markers, faction and rewards, all or nothing (docs/modding/custom-quests.md)
  cdkit-cli quest-door <name> --door <gimmick> --at x,y,z [--yaw deg] [--level <path>] [--missions k,..] [--items k,..]
        [--ground] [--new-key <Internal> --key-name <text> [--key-desc <text>] [--consume] [--reward <quest>:<objective>]] --project <dir>
        a door of its own that quest steps or keys open (the game's unlock list); --list the lockable doors,
        --placed --project <dir> the project's doors, --remove <uuid> --level <path> --project <dir> takes one out
  cdkit-cli travel-point --at x,y,z [--slot <name>] [--yaw deg] [--ground] [--map-name <text>] --project <dir>
        a fast-travel point of its own: an Abyss Nexus in a free nexus slot of the game (stand on it, then travel there
        from the map); --slots --at x,y,z the free slots there, --placed the project's points, --remove <slot> takes one out
  cdkit-cli weather [list [--all]] | presets | fields [--class C] | show <stage|sequence|preset> [--all]   the weather
        stages (chance, repeat, condition, regions), presets and sequences by named fields (docs/formats/weather.md)
  cdkit-cli weather set <stage|sequence|preset> <field|loops|key <track> <key>> <value> [--block N] (--project <dir> | -o <file>)
        a weather value (cloudiness, windSpeed, AtmosphereConstant._cloudAlpha ...; its non-zero keys follow), the
        ING repeat count, or one key of a keyed track
  cdkit-cli weather stage <stage> chance <%> | every <6h> | reset <time> | condition <text|-> | regions <k,k|->
        | exclude <k,k|-> | time <from> <to> <else> --project <dir>   when and where a weather stage plays
  cdkit-cli weather new <Name> --like <weather stage> --project <dir>   an own weather: a stage copy with its own
        sequence in the template's weather quest (it takes part in the roll)
  cdkit-cli weather texture [<game texture> <picture> --project <dir>]   the sky and cloud textures / one replaced
  cdkit-cli weather sky [<_starRatio|_milkyWayRatio|_moonTexture|_milkyWayTexture> <value> (--project <dir> | -o <file>)]
        the night sky of miscellaneous/postprocess/default.xml: its parameters / one set (a text patch)
  cdkit-cli gimmick <chart> | --check [--every N] | --pools | --record <Type>:<index>   gimmick runtime charts and their
        frame-event pools: one chart's states and references, every chart to the byte against the pools, the pools by use,
        one pool record's reads; --project <dir> [chart]: the charts a project's build generates, checked against its
        pools and cache; --xml-check / --stats: the game XML against the charts, list statistics (docs/formats/gimmicks.md);
        --dump <dir>: every state and chart with its flags and XML attributes as TSV (research)
        --attr-map <Type> [--examples [--op <rva>[,<rva>..]]]: which record leaf each FrameEvent attribute sets (--op: the
        value table of those fields); --attr-check: every attribute a
        new frame event may set, written on each native record, must leave it unchanged
  cdkit-cli gimmick-new <game gimmick> <name> --project <dir>   an interactive object of its own: a copy of a game gimmick
        with a prefab of its own to place (docs/modding/gimmick-charts.md); gimmick-remove <key> --project <dir> takes it out
  cdkit-cli gimmick-edit <key> show | templates | list | add-state | remove-state | end-frame | inherit | branch-add
        | branch-remove | frame-add | frame-remove | state-attr ... --project <dir>   its chart: states, end times, branches,
        frame events, state settings (SaveState, Interactionable ...)
  cdkit-cli nav [path filter] [--check] [--keys]   navigation voxel files; --check: byte-identical round trip of every chunk;
        --keys: the detailed chunks with their world origin
  cdkit-cli road [path filter] [--check] | --node <id> --at x,y,z (--project <dir> | -o <file>)
        inspect baked road graph sectors or move a node in a matching sector; edits ship as a full project file;
        --check: every sector, .road graph and .roadidx index read and written back byte-identical
  cdkit-cli routes --at x,z[,y] [--radius m] | --check [--every N] | --patrols [--list] | --ai-stats | --header-check
        stage routes near a spot, the route editor's read-back check, patrol templates, the stage header rebuilt
  cdkit-cli routes --new-stage <name> --start x,y,z [--template t] [--route-from f] [--native path] [--size m] [--open]
        [--no-patrol] [--no-activate] [--character k] [--yaw deg] [--anim clip] [--ai-type n] [--strip-player]
        [--name text] --project <dir> | --new-stage --native-list <p1>;<p2> --character-list <k1>;<k2> --start-list <x,y,z>;<x,y,z>
        --stem-list <s1>;<s2> --no-activate --project <dir> | --new-patrol <paseq> --start x,y,z [--route n] [--spline-from f] --out <dir>
        | --patrols-anywhere [--spline-from f]   an own patrol or native-cloned NPC stage, batch cloning, or a new patrol
  cdkit-cli routes --point <paseq> <route#> move <n> x,y,z | insert <after> x,y,z | remove <n> --project <dir>
        a stage route's points edited as the world editor's Routes do (the n-th route of the file, points from 0)
  cdkit-cli routes --gaps <paseq> [--project <dir>] | --shape <dx,dz;dx,dz;..> --start x,y,z   legs over unwalkable ground
  cdkit-cli routes --faction-routes [--at x,z [--radius m]] [--check [--limit n]]
        | --faction-routes --faction-move <row> <spline> <point> --to x,y,z --project <dir>   faction node patrol
        splines and faction roads (factionnodespawninfo / factionwaypoint), a point moved as a table patch
  cdkit-cli terrain-hill <x> <z> <top> <r_top> <r_edge> --project <dir> | --normal-check <x> <z>   a hill / island (heights, heighttable, normals)
  cdkit-cli terrain-import <tx> <tz> <heights.f32> --project <dir> [--blend <texels>] [--region r.u8] [--extra-region e.u8] [--mask m.rgba] [--color c.rgba]
                     | --export <out.f32> | --export-layers <prefix>   a tile's ground from a 512x512 float32 height map, and its material maps
  cdkit-cli terrain-brush <x> <z> [--to x,z] [--mode raise|lower|flatten] [--radius m] [--strength n] [--shape 0|1|2] [--target m] --project <dir>
        the height brush along a stroke: raise / lower by --strength metres a dab, flatten towards --target (default: the ground there)
  cdkit-cli terrain-material <material> <x> <z> [--to x,z] [--radius m] [--strength 0..1] [--shape 0|1|2] --project <dir>
        | --list | --at <x> <z>   paint a ground material (region:channel or part of its texture path) along a stroke, list them, or pick one
  cdkit-cli terrain-vegetation paint <x> <z> [--to x,z] [--radius m] [--shape 0|1|2] [--trees a,b|all] [--seed N] --project <dir>
        | erase <x> <z> [--to x,z] [--radius m] [--shape 0|1|2] --project <dir> | list [--assets]
        native trees painted along a stroke into the levels that own each spot, erased from under it, or listed
  cdkit-cli ai [--list] | --chart <key> | --character <key> [--project <dir>] [--package <name>] [--depth N] [--detail] [--ids] | --types [--all]   AI charts as trees, research gaps
  cdkit-cli ai --check | fields <type>#<index> | set <type>#<index> <n> <value> | add-item <container> <item> [--at n]
        | remove-item <container> <n>   (--project <dir> | -o <file>)   writing aichart.pai: the writer's check, an
        item's or action's values, a value set, an item copied (with what it uses) or removed (docs/formats/ai.md)
  cdkit-cli ai copy-chart <chart key> --as <name> (--project <dir> | -o <file>) | copy-chart --check
        | own-chart <characterinfo key> [--as <name>] --project <dir>   a chart of its own: a copy under a new key
        (packages, states, handlers and lines copied, the leaves shared until edited); own-chart also points the
        character at it; --check copies every chart and reads it back
  cdkit-cli skill [tree key | skill key | internal name] [--lang ger] [--all]   skill trees, levels, costs, requirements
  cdkit-cli skill-edit <skill> [fields] | set <n> <value> | cost <level> <count> [--item k]  [--tree t] --project <dir>
        a skill's values (cooldown, levels, resources, effects), its costs, its node's place and parent (skills.md)
  cdkit-cli skill-new <tree> --like <skill> --name <Internal> [--text <name>] [--desc <text>] [--parent <skill>]
        [--x X --y Y | --column C --grid-row R] --project <dir>   an own skill: copies of the skill and its knowledge, a node
  cdkit-cli row <table> <key> <field>[#n] <value> [--raw] (--project <dir> | -o <dir>)   edit a table row (--raw: field as hex)
  cdkit-cli region-paint --at x,z --radius m --like x,z [--bitmap key] [--table t] (--project <dir> | -o <dir>) | --check
        a circle of the region bitmap (bitmapposition 1000001) gets the region of another spot (new land out of a
        prohibited zone; --table bitmapposition.dlc_01: the DLC's own bitmap, read after the base one); --check: the
        bitmap re-encoded unchanged must equal the game's bytes
  cdkit-cli item-create --name <name> --internal <CDKIT_...> [--from <key>] [--tier <1-5>] [--level <n>] [--durability <n>] [--stack <n>] [--price <amount>]
        [--passive <skill-key[:level]> ... | --clear-passives] [--drop <dropset>] [--drop-chance <percent>] --project <dir> [--game <dir>]
  cdkit-cli item-edit <item key> [--tier <1-5>] [--level <n>] [--durability <n>] [--stack <n>] [--price <amount>]
        [--passive <skill-key[:level]> ... | --clear-passives] [--field <path=value> ...] --project <dir> [--game <dir>]
  cdkit-cli drop-create --internal <CDKIT_...> --entry <kind,target,chance,min,max> [--entry ...] [--from <drop-set>] --project <dir> [--game <dir>]
        create a project drop set and reward rows (kind 0=item, 4=knowledge, 7=character; chance is percent)
  cdkit-cli texture-match (--dir <sources> | --files <f1,f2...> | --map <source-target.tsv>)
        [--candidate-map <reference-target.tsv>] [--candidate-dir <references> ...]
        [--candidate-file <path> ...] [--candidate-path <game-path> ...]
        [--replace] [--project <dir>] [--game <dir>]   match local candidates by name; only verified game paths write
  cdkit-cli equipment-unlock --items <key[,key...]> --allow <characters> --project <dir> [--game <dir>]
        select exact iteminfo keys and characters to add; look up keys with table iteminfo.
        Existing permissions stay; covers armor, weapons, quest wearables, disguises and faction uniforms.
        Bulk mode remains: [--source kliff,oongka] [--allow damiane,oongka,yahn]; --target aliases --allow.
  cdkit-cli row-add <table> --from <key> [--key <k>] [--name <stringKey>] (--project <dir> | -o <dir>)   new row (copy)
  cdkit-cli row-remove <table> <key> (--project <dir> | -o <dir>)
  cdkit-cli row-list <table> <key> <field>[@n] show [--limit N] [--leaves] | add [--at i] [--copy i | --from-row k | --hex b] [n=v..] | remove <i>
        variable-length lists of a row: elements copied in / removed, the count follows (--project | -o)
  cdkit-cli place <level> <prefab> <x> <y> <z> [--yaw/--pitch/--roll deg] [--scale s|sx,sy,sz] [--chunk N]
        [--copy-overrides] (--project <dir> | -o <file>)
        a new instance: the prefab as it is (--copy-overrides: a copy of one the level has, with its overrides)
  cdkit-cli tree-fix <prefab-or-level-reflection-file> -o <output-file>   repair legacy inline PAT TreeComponents
  cdkit-cli scene <level|prefab|mesh> [-l] [--textures] [--compare] [--ground-fit <mesh>]   mesh instances a level or prefab expands to
  cdkit-cli navcollide <x0> <z0> <x1> <z1> -o tris.bin [--levels list.txt] [--skip a,b] [--margin m]   static collision of an area (+ .json)
  cdkit-cli navgen <x0> <z0> <x1> <z1> [--compare] [--project <dir>] [-o <dir>] [--levels list.txt] [--no-sublayer] [--existing]
        [--no-objects] [--no-water] [--threads N] [--terrain-offset m]
        NPC navigation voxels of an area from terrain, collision and water; --compare: against the game's chunks;
        --project without -o: full copies of the touched .nav files INTO THE PROJECT (they then ship instead of the
        build's generated navigation); -o: into a folder (with --project: the project's terrain and levels, nothing written to it)
  cdkit-cli texture <path | terrainlayer:X:Z> -o out.ppm [--size N]   a texture as the 3D view loads it
  cdkit-cli texture encode <image|.dds> <out.dds> [--like <game texture>] [--format bc1|bc3|bc4|bc5|bc7|bc6h] [--mips N]
        [--iterations N]   a picture as a DDS in the game's formats (BC7 by default); --like: that texture's size, format, mips
  cdkit-cli texture edit <source.png|.dds> <output.png|.dds> --op <name> [--value N] [--format bc7] [--mips 0] [--overwrite]
        operations: grayscale invert sepia brightness contrast saturation hue gamma posterize threshold warm cool opacity alphaCutoff
                    red green blue alphaView flipH flipV rotate90 rotate180 rotate270 blur sharpen
  cdkit-cli texture brush <source.png|.dds> <out.png|.dds> --mode erase|restore --point x,y [--point x,y ...] [--radius 12] [--format bc7] [--mips 0]
        apply a circular Alpha brush along image-space points; DDS uses BC7 unless another format is selected
  cdkit-cli texture recolor <source.png|.dds> <folder> [--format bc7] [--mips 0]   four hue variants
  cdkit-cli texture layer <base> <overlay> <out.dds> [--opacity 100] [--mode normal|multiply|screen]
  cdkit-cli texture layer-project <source.cdlayers> <out.png|.dds> [--format bc7] [--mips 0] [--overwrite]
  cdkit-cli texture decode <source.dds> <out.png> [--overwrite]   decode DDS and export PNG
  cdkit-cli texture upscale <input.png|.jpg|input-folder> <output.png|.jpg|output-folder> --engine <realesrgan-ncnn-vulkan.exe>
        [--model realesrgan-x4plus] [--scale 2|3|4] [--tile N] [--gpu N|auto] [--models dir]
        [--threads load:proc:save] [--tta] [--verbose] [--overwrite] [--top-level-only]
        optional Real-ESRGAN NCNN; verifies and atomically commits each image; folders recurse by default
  cdkit-cli texture icon <source.png|.dds> <out.png> [--theme silver|gold|obsidian] [--zoom 100] [--angle 0]
  cdkit-cli pathc <texture path> | --check   a texture's meta/0.pathc entry (header, block info) / the file written back
  cdkit-cli pam <path> [--obj out.obj] | pam --check [--every N] [--list]   static mesh structure, OBJ export, round trip
        pam <path.pam> --no-lods --project <dir>   disable reduction using the full mesh at every native LOD slot
  cdkit-cli pat <path> | pat --check [--every N]   tree structure (LODs, draws, nodes, materials), round trip
  cdkit-cli animation <character> --list [--filter text] | --roles | --swap <game clip|@role>=<new clip> | --remove <game clip|@role> --project <dir>
        own animations: the clips a character plays, one replaced for that character only (clips relative to character/motion/)
  cdkit-cli prefab-index <name> | --check   the prefab name index (partprefabtable.pappt): an entry / every part list
        against its prefab file (a project build adds its new prefabs to the index)
  cdkit-cli pac <game-path|local.pac> [--group id | --exclude-group id[,id...]] [--cloth --pin-particles 1,2 | --unpin-particles 1,2 (--project DIR | -o out.pac)] | pac --check [--every N] [--list]
        --game-path <context.pac> | --skeleton <file.pab> supplies rig context for local PACs; --project overlays project files
        pac <game-path|local.pac> --glb out.glb | --import edited.glb (--project <dir> | -o out.pac)   rigged export/import
        cloth / head blocks (cloth variants: the new vertices are bound to the cloth particles)
        pac <path> --cloth   the cloth simulation block, the collision shapes and the vertices' particle binding
        pac <path> --jiggle-info | --jiggle-contribution 0..100 [--jiggle-lod all|0..3] [--jiggle-bones 0,2] [--jiggle-submeshes 1] [--jiggle-min-y n] [--jiggle-max-y n] (--project dir | -o out.pac)
        pac <hair.pac> --hair-info | --hair-op comb|length|curl|smooth --hair-strands 0,1 [--hair-amount n] [--hair-direction x,y,z] [--hair-symmetric] (--project dir | -o out.pac)
        pac <path> --hair-create --hair-stroke "x,y,z;x,y,z;..." [repeat] [--hair-normal x,y,z] [--hair-width m] [--hair-bone N] [--hair-material N] [--hair-segments 3..31] [--hair-surface N --hair-snap-radius m --hair-tip-lift m] (--project dir | -o out.pac)
        --hair-surface projects samples onto its nearest scalp triangle; radius bounds the snap and tip-lift grows away from the scalp
        pac <path> --collider-info | --collider-edit INDEX [--collider-radius m] [--collider-length m] (--project dir | -o out.pac)
        Jiggle byte +38 low-nibble control follows the traced 1.0.0.2944 consumer; it does not activate its solver.
        Jiggle bone indexes come from --jiggle-info; hair comb/curl are +/-10m, length scale 0..20, smooth 0..1.
        --group game: the official groups only, the skeleton read from them too (a mod group in front, DMM's, ignored)
  cdkit-cli pbd <path> [--project <dir>] | pbd --check [--every N] [--list]   static-mesh cloth (.pbd): its parts, particles and constraints;
  cdkit-cli pbd simulate <mesh.pam> [--cloth-time seconds] [--cloth-gravity 0..4] [--cloth-wind 0..30] [--cloth-wind-frequency 0.05..4] [--cloth-damping 0.8..1] [--cloth-iterations 1..16] [--project dir] -o <preview.obj>   approximate static-cloth snapshot;
  cdkit-cli pbd pins <mesh.pam> --vertices 1,2,3 (--pin | --unpin) (--project dir | -o out.pbd)   edit PBD v16 fixed points;
        every file read and written back byte for byte
        pbd --rebind-check [--every N] [--reversed] [--list] [--why]   every v16 .pbd rebuilt for its own .pam (as an edited mesh
        is) and compared with the game's; --reversed feeds the vertices backwards (the nearest-vertex binding)
  cdkit-cli pac-rewrite <game .pac> <skeleton .pab> -o <out.pac>   research: a game .pac through the import's writer
  cdkit-cli hkx <path | mesh> [--obj out.obj] | hkx --check [--every N] | hkx --from-hulls <hulls.obj> -o out.hkx   Havok collision shapes
  cdkit-cli render-audit [--sample N] [--check-lods | --tree-lods]   parallel mesh/material and software raster sample
  cdkit-cli thumb <game-path> | --item <iteminfo-key> [--wear-on kliff|damiane|oongka|yahn] | --character <key-or-name>
                 [--variant N] [--quality fast|balanced|high|ultra] [--size N] [--texture-size N] [--no-textures]
                 [--max-triangles N] [--supersample 1-4] [--yaw deg] [--pitch deg] [--zoom 0.25-4]
                 [--background transparent|white|black|#RRGGBB] [--project DIR] -o <file.png>  preview an edited asset or entity
  cdkit-cli item-icon [<iteminfo-key>] [--prefab <game-path> | --wear-on kliff|damiane|oongka|yahn [--variant N]]
                     [--theme silver|gold|obsidian] [--icon-zoom 60-220] [--angle degrees] [--offset-x px] [--offset-y px] [render-quality options] [--project DIR] -o <file.png>
  cdkit-cli capture (--level <path>[;..] | --at x,z [--radius m]) [--project <dir>[;<dir>..]]
        [--camera x,y,z,yaw,pitch,distance | --target x,z [--distance m] [--pitch deg] [--yaw deg]] [--snap-ground]
        [--size WxH] [--supersample 1-4] [--reach m] [--no-terrain] [--no-proxies] [--with-installed] -o <file.png>
        the 3D level view's picture without the editor: game levels with the projects' changes stacked (the first
        --project wins), software rendered; the camera as world.camera.set takes it (yaw / pitch in degrees)
  cdkit-cli effect <path.pae> [--json] [--project <dir>]   a particle effect's emitters (docs/formats/effects.md)
        --set "<emitter> <key> <value>..[;..]" (--project <dir> | -o <file>)   keys: color emissiveColor brightness
        emissiveBrightness opacity scale lifetime spawnTerm spawnCount maxParticles render
        --frames <dir> [--count N] [--fps N] [--start S] [--size WxH] [--path x,y,z;..] [--speed m/s]   the approximate
        preview as PNG frames along a sample route (--set without --project / -o: previewed only)
  cdkit-cli npc-render-audit [--sample N] [--seed N] [-o report.csv]   random character appearance, prefab, PAC rig, material and texture audit
  cdkit-cli world-info [--proxies-at x,z[,height]]           sectors, proxies, proxy clusters and terrain tiles of the open world
  cdkit-cli world-load [--sector X,Z] [--threads 1,4,16]   time neighbouring placement reads and prefab expansion
  cdkit-cli pam <path> --import in.obj (-o out.pam | --project <dir>) [--scale k] [--z-up] [--smooth] [--material <name>]
  cdkit-cli pam <path> --collider-add [--name label] (--project dir | -o out.pam)
  cdkit-cli pam <path> --collider-remove index (--project dir | -o out.pam)
  cdkit-cli pam <path> --collider-edit index [--name label] [--center x,y,z] [--axis x,y,z] [--collider-length m] [--collider-radius m] (--project dir | -o out.pam)
  cdkit-cli pam <path> --uv-transform [--vertices 1,2,3 | --faces 0,4] [--uv-scale-u n] [--uv-scale-v n] [--uv-offset-u n] [--uv-offset-v n] [--uv-rotation deg] (--project dir | -o out.pam)
  cdkit-cli pam <path> --extrude-faces 0,1 --extrude-distance 0.1 (--project dir | -o out.pam)
  cdkit-cli pam <path> --subdivide-faces 0,1 (--project dir | -o out.pam)
  cdkit-cli pam <path> --inset-faces 0,1 --inset 0.15 (--project dir | -o out.pam)
  cdkit-cli pam <path> --loop-cut-edges 10:11,11:12 --loop-cut-at 0.5 (--project dir | -o out.pam)
  cdkit-cli pam <path> --refit-reference body.obj --vertices 1,2,3 [--refit-blend 1] [--refit-max-distance 0.5] [--refit-offset 0] [--refit-falloff-rings 2] [--refit-rigid | --refit-soft] (--project dir | -o out.pam)
  cdkit-cli pam <path> --refit-setup fit.cdkit-refit.json --vertices 1,2,3 (--project dir | -o out.pam)
  cdkit-cli pam <path> --uv-project xy|xz|yz [--uv-tile 1] [--vertices 1,2,3 | --faces 0,4] (--project dir | -o out.pam)
        replace a static mesh (and its .pamlod) by an OBJ; --material puts every face on one of its materials
        [--no-collision | --collision-only]   its collision (.hkx) is written as the game's native triangle mesh;
        a cloth mesh's .pbd (version 16) is rebuilt so the new vertices follow the simulation
  cdkit-cli import-model <model> --name <name> --project <dir> [--asset-kind static|tree] [--engine-material Standard]
        [--dir object/...] [--up-axis x|y|z] [--no-collision]
        [--engine-material-map source=family,...] [--scale k] [--z-up] [--smooth] [--physics stone] [--tree]
        imports exchange models as static objects by default; --tree converts them to native PAT while preserving source materials
  cdkit-cli convex <in.obj> [--scale k] [--z-up] [--hulls N] [--obj out.obj]   the convex parts an OBJ decomposes into
  cdkit-cli character <model.fbx> [--target <character type>] [--fit proportions|stretch] [--map] [--obj fitted.obj]
        [[--clip <name> | --game-clip <paa>] --frame N --pose-obj posed.obj [--stretch]] [--parts a.glb;b.glb] [--skeleton-json out.json]
        an animated model against a game skeleton: bones, the automatic mapping, clips (nothing written into a project)
  cdkit-cli import-character <model.fbx> --name <name> --project <dir> [--target <character type>]
        [--fit proportions|stretch] [--scale <CharacterScale>] [--no-clips] [--replace]   a character into the project
  cdkit-cli character-targets [word]   every game character type a model can be imported onto (humans, animals, mounts ...)
  cdkit-cli unreal <package.mhpkg|.zip|.uproject> [--engine <UE dir>] | --list   skeletal meshes exported through Unreal
  cdkit-cli npc --project <dir> --internal <Name> --name <text> --behaves-like <characterinfo key>
        (--character <imported> | --looks-like <key> | --appearance <app_xml> [--skeleton <pab>] [--variation <pabc>]) [--scale f]
        [--desc <text>]
        [--faction k] [--ally k] [--groups a,b] [--loot item:percent:min-max;...] [--equip item,item] [--key k]
        | --list | --show <key> | --remove <key>   an NPC made from scratch (docs/formats/npc.md), as the editor's NPC manager writes it
  cdkit-cli letter-new <InternalName> --title <text> --text <text|file> [--desc <text>] [--lang eng] [--all-langs] --project <dir>
        [--page2 .. --page14 <text|file>] [--key k] [--at x,y,z [--yaw deg] [--level <level>]]
        own letter: [--look <item>] [--kind <item>] [--icon <stringinfo key> | --icon-file <png/jpg>] [--pin <stringinfo key>]
        [--price N] [--knowledge <knowledgeinfo key>|new [--knowledge-like <key>] [--knowledge-title <t>] [--knowledge-desc <t>]]
        [--page-knowledge <k>,<k>,..]   knowledge per page: a knowledgeinfo key, new (the letter's own entry) or - (none)
        [--page-pictures <p>,<p>,..]    a book's page pictures: a game texture (character/texture/...dds), a picture file
                                        (an own page, 512 x 1024) or - (the look's)
        or a copy of a game item: --from <readable item> (the options above still apply, except look and kind)
        a readable letter: item, use, title / description / pages (line breaks -> <br/>) (docs/formats/letters.md)
  cdkit-cli letter-place <item key> <x> <y> <z> [--yaw deg] [--level <level>] --project <dir>   a spawn of it in a level
        (without --level: the level that owns the spot, as the editor picks it)
  cdkit-cli letter --list | --show <item> | --remove <item> --project <dir>   the project's letters
  cdkit-cli letter --templates [--lang ger]   the game's readable items a letter can copy (--from)
  cdkit-cli letter --choices [looks|kinds|icons|pins|knowledge|pages] [--lang ger]   what an own letter is made of
  cdkit-cli table-import <table> <file.csv> --project <dir>   the CSV's changed cells into the project's patch
  cdkit-cli anim <path.paa> [--skeleton <path.pab>] | anim --check [--every N]   animation tracks, round trip
        anim <path.paa> --lod <skeleton.pab> -o <out_lod.paa> | anim --lod-check [--every N]   the LOD copy distant
        NPCs play: made from a clip by the game's rules / compared with every game _lod.paa (--why: the bones of misses)
        anim --glb-check [--every N]   every Nth clip (2000) exported as a skeleton GLB, imported back, poses compared
        anim [prefix] --face-check [-v]   check scalar facial clips, preview and GLB round-trip poses (including LOD)
  cdkit-cli anim-files <path> [--values] | anim-files --check [--every N] [--ext a,b] [--clips]   the files around
        animations and characters (.paa_metabin .pashv .pabv .paasmt .paccd .paatt .motionblending .uianiminit .pcg
        .pma .pas .pab .pabc, docs/formats/character.md): one file decoded, or each family read, written back and
        compared (--clips: every metabin's length against its .paa)
        anim-files <file.motionblending> --set-animation <index>=<clip> (--project <dir> | -o <file>)   one blended clip swapped
  cdkit-cli customization <file.paccd> [--set key=value[,key=value]] [--params <decorationparam xml>] [--project <dir>]
        a character customization's decoration parameters by name; --set writes the changed file into the project
  cdkit-cli variation <file.pabc> --skeleton <file.pab> [--bone <name> [--scale x,y,z|f] [--length f] --project <dir>]
        a skeleton variation's proportions per bone; --bone edits one bone's segment scale / length into the project
  cdkit-cli levels [--tree <level> [--depth N]] [<level> [--meshes]] | --at x,z[,y] [--radius m]   level boxes, the level tree
        and its phases; --at: the place there, the level new objects go into, the levels the world shows around it
        and their groups; --streaming x,y,z: what the game loads with the player there (its distance rule);
        --make-area <name> --box x0,y0,z0,x1,y1,z1 [--interior] [--template <level>] -o <file>: a new empty area
        level (New area...; --template: e.g. a small game sector for a new sector_X_Z)
  cdkit-cli spawns [--at x,z [--radius m] [--swap <character> --project <dir>]] [--node <factionnode>] [--rule <name|key>] [--pools]
        [--lang ger]   where characters spawn: markers, faction nodes with their stages, roads and patrols, regions,
        auto-spawn rules (docs/formats/spawns.md); --swap: the nearest shop keeper / scene actor becomes that character
  cdkit-cli spawn-who rule|pool|faction|group [<key> [set @at v | add @list character|group <k> [n] | member @list <k>
        | copy @list | remove @list <i>]] (--project <dir> | -o <dir>)   who spawns: time slots, groups, counts, chances
  cdkit-cli schedule <name|path> | --check   NPC daily routines (.paschedule); --check: every schedule and baked path
        (.paschedulepath) read to the byte, written back byte-identical, paths held to the loader's stamp / slot rules,
        the schedule index (.paschedulectx) and the path baker against every game path; <name> set <entry> <node>
        <field> <value> --project <dir>: a routine value (a moved stop bakes the entry's path again)
  cdkit-cli pastage <name|path> [--json] | --check [--every N]   stage charts: states, branches, function calls;
        --check: read to the byte and written back byte-identical (docs/formats/sequencer.md); <name> set <path> <value>
        | remove <path> | add-state <name> [--like <state>] [--keep] | add-branch <state> <target> [--like <path>]
        [--ui <panel>,<command> | --timeline-end | --condition <text>] [--stage <stage key> --stage-state <state>]
        | add-call <state> <functions_48|58|68> <type> [--like <path>] | add-value <name> Int32|Bool [initial]
        --project <dir>; --cond-check: the branch conditions against the writers (research)
  cdkit-cli shader <path|name> [--disasm] | --check [--every N] | --material <name> [Element=Value ...] [--files]
        compiled shaders (.padxil): stage, signatures, bindings, what the cache name stands for (render pass, pipeline,
        entry point, permutation) and DXC's disassembly; --check: every file written back byte-identical, its hash and
        name checked; --material: the shaders a material draws with (docs/formats/shaders.md)
  cdkit-cli spawn-spot <x> <z> [--reach m] [--level a;b] [--keep x,z,r]   play mode's spawn on free ground (terrain, collision)
  cdkit-cli groundcover <x> <z> [radius] [--level <palevel>]   the editor's scattered ground cover around a point
  cdkit-cli terrainprobe <level> <mesh-substring> -o out.csv   research: vertex heights above the height map
  cdkit-cli set <path> <field> <value> [--chunk N] [--full] (--project <dir> | -o <file>)
        field like [3]._components[0]._worldTransform[9]; edits the project copy if there is one
  cdkit-cli string <paloc path> <key> <text> [--category N] [--full] (--project <dir> | -o <file>)
  cdkit-cli patch-diff <game path> <base file> <modified file> -o <patch.cdpatch>   text, stage-header rows, or checked hex
  cdkit-cli text-add <paloc stem> <key> <text> [--lang eng|ger,fre|all] (--project <dir> | -o <dir>)   per language
  cdkit-cli text-tsv export <paloc path> <out.tsv> [--only a,b] [--project <dir>] | import <paloc path> <in.tsv>
        --project <dir>   the string editor's TSV export / import (category, key, text)
  cdkit-cli text-remove <paloc path> <key>... --project <dir>   own entries removed, changed game texts back
  cdkit-cli exe <rtti-find|builds|archive|string-id|strings|vtable-find|read|string-xrefs|disasm|callers|vtable-slots|insn-grep|sigs-check|aob-make|sigport> ...   offline analysis of the game's program, as JSON (docs/formats/exe-analysis.md)
  cdkit-cli dev reprove [--names a,b]   carry the signatures from the newest archived build to the installed one: proposals in a file, no registry changed
  cdkit-cli text-hash <key>... [--tag N]   pa_checksum of a key (questdialog lines), --tag: localizable u64 key
  cdkit-cli install <group> [--language <hex>] [--optional]   mount <game>/<group> at highest priority (writes
                                    meta/0.papgt); --language / --optional: as a language pack (voice groups)
  cdkit-cli uninstall <group>

  --game <dir>  game folder (default: CDKIT_GAME or the Steam library)

Game-program MCP tools (the CLI command and MCP tool use the same name)
  cdkit-cli program jobs.wait [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program jobs.status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program jobs.list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program dev.status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program dev.help [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.archive_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.archive_extract [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.strings_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.strings_export [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.table_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.table_rows [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.table_diff [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.table_patch [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.texture_to_png [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.mesh_preview [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.asset_read [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.asset_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program dev.archive_diff [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.ui_tree [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.css_probe [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.mod_validate [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.project_build [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.mod_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.files_loaded [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.file_override_set [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.file_override_clear [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.game_status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program fmt.game_log [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.rtti_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.builds [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.string_id [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.strings [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.vtable_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.read [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.string_xrefs [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.disasm [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.callers [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.vtable_slots [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.insn_grep [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.sigs_check [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.aob_make [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.sigport [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.proofs_check [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program exe.schema_derive [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program crash.report [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program log.plugin [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program log.timeline [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program log.stamp [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program state.status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program state.checkpoint [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program state.rollback [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program state.restore_vanilla [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program store.gc [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.start [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.end [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program capture.game [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.game_start [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.game_stop [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.wait_world [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.read [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.player_state [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.world_state [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.table_live [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.actors_near [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.actors_watch [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.inventory_state [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.teleport [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.set_time [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.places_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.places_import [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.places_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.world_survey [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.game_save [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.game_load [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.kit_status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.set_weather [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.free_camera [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.spawn_npc [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.spawn_item [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.drop_items [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.godmode [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program trace.system [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program trace.view [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ttd.record [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ttd.walk [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program re.search [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program re.lookup [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program scenario.list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program scenario.run [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program regression.run [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program scenario.baseline_update [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program image.probe [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program image.diff [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program image.mockup_compare [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program flightrec.status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program flightrec.install [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program flightrec.uninstall [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.pad [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.ui_root_state [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.ui_focus [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.ui_element [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.open_panel [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.screen_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program ctl.open_screen [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program dev.mod_reload [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program dev.ui_iterate [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.keys [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.click [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.wheel [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.action [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.mode [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program drive.actions_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program port.update [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program port.snapshot [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program port.snapshot_diff [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program port.impact [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program port.pair [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program release.package [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program release.install [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program release.install_status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program release.uninstall [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program release.cold_start [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.cloud_restore [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.update_guard [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.testsave_capture [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program session.testsave_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.status [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.rtti_vtable [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.objects_find [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.object_typeof [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.object_read [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.object_explore [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.mem_read [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.aob_scan [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.ping [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.perf [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.log [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.mem_write [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.mem_alloc [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.mem_free [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.call [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.dll_load [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.dll_unload [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.dll_list [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program probe.plugin_reload [--field value ...] [--args-json OBJECT] [--port N]
  cdkit-cli program dev.native_build [--field value ...] [--args-json OBJECT] [--port N]
```


## Direct tool commands

Every registered game-program tool is also a CLI command with the identical tool name: `cdkit-cli program <tool-name> [--field value ...] [--args-json OBJECT] [--port N]`. Every editor tool is callable through `cdkit-cli editor <tool-name> [arguments]` while its editor endpoint is running. The argument names, required fields, and safety behavior below match the shared tool catalog. These commands are listed here in full so this page stands on its own.

## Game-program commands

| CLI command | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `cdkit-cli program jobs.wait` | `jobId`*: string, `timeoutMs`: integer 0..110000 | read | Wait up to timeoutMs (0-110000, default 30000) for a job a long-running tool returned (its jobId) and return its state: running, or done with ok and result / error. Timing out does not stop the job. |
| `cdkit-cli program jobs.status` | `jobId`*: string | read | A job's state without waiting (running, or done with ok and result / error). |
| `cdkit-cli program jobs.list` | none | read | The MCP jobs of this editor session (the last 64): id, tool, running, ok. |
| `cdkit-cli program dev.status` | none | read | The dev service: process id (the same while it lives), port, start time, tool groups, jobs, the game folder and whether the game runs, the active session. |
| `cdkit-cli program dev.help` | `topic`: string | read | Start here in a new session: workflows, every tool by group, where to look things up. topic narrows it: a workflow name, a group name or "docs". |
| `cdkit-cli program fmt.archive_find` | `pattern`*: string, `limit`: integer 1..1000 | read, job | Game files by a regular expression over their path: vpath, group, size, stored size, flags; total counts every match. |
| `cdkit-cli program fmt.archive_extract` | `vpath`*: string, `out`: string, `plain`: boolean | job | One game file to a local file (exact path only; never into the game folder). plain: a texture as an ordinary DDS. |
| `cdkit-cli program fmt.strings_find` | `text`*: string, `lang`: string, `limit`: integer 1..1000 | read, job | Localized text holding a substring: table, key, text; total counts every match. |
| `cdkit-cli program fmt.strings_export` | `table`*: string, `lang`: string, `only`: string | job | One string table as TSV to a file (`cdkit-cli text-tsv`). |
| `cdkit-cli program fmt.table_list` | `filter`: string | read, job | The data tables: name, rows, schema class. |
| `cdkit-cli program fmt.table_rows` | `table`*: string, `keys`: array, `names`: string[], `fields`: string[], `lang`: string, `all`, `conditions`: boolean, `from`, `fromSchemas`: string | read, job | Rows decoded by CDKit's schema, field by field: the bits as `value`, a labelled `guess` beside them where the schema gives only a width, `empty`, `_conditions` as text; with no keys or names the row list; `all`: every row's fields in a file, the rows the schema does not read named; `from`: vanilla, current or a folder. |
| `cdkit-cli program fmt.table_diff` | `table`*: string, `from`, `to`, `fromSchemas`, `toSchemas`, `project`: string, `recordA`, `recordB`: string or integer | read, job | Two copies of a table, field by field: changed, added, removed rows, each value before and after, every row not compared with why; or two rows of one copy. |
| `cdkit-cli program fmt.table_patch` | `table`*: string, `intents`*: object[], `project`: string | read, job | A dry run of edits, nothing written: before and after per edit, every edit that does not apply with why. |
| `cdkit-cli program fmt.texture_to_png` | `vpath`, `file`: string, `from`: current or vanilla, `max`: integer 16..4096, `mip`: integer, `alpha`: checker, keep or ignore, `sprite`: string | job | A .dds or a UI atlas picture as a PNG file: path, size, source format, mip. |
| `cdkit-cli program fmt.mesh_preview` | `vpath`, `file`: string, `from`: current or vanilla, `lod`: integer 0..7, `size`: integer 64..2048, `views`: string[], `textured`: boolean | job | A mesh's flat-shaded views as a PNG file, its counts, bounds and a colour legend; `textured` or a prefab: one textured picture. |
| `cdkit-cli program fmt.asset_read` | `vpath`, `file`: string, `from`: current or vanilla, `select`: string, `depth`: integer 0..64, `offsets`, `prove`, `names`: boolean | read, job | A reflection asset as lines of path, type, value and byte offset; long lists in a file. |
| `cdkit-cli program fmt.asset_find` | `pattern`*, `field`*: string, `value`: string, number or boolean, `max`: integer 1..5000, `from`: current or vanilla | read, job | Values across reflection assets: path, value, byte offset per hit. |
| `cdkit-cli program dev.archive_diff` | `vpath`*: string, `from`, `to`: vanilla, current or a folder, `context`: integer 0..20, `maxLines`: integer 10..5000 | read, job | One game file between two sources: a unified diff, or sizes and the first differing byte. |
| `cdkit-cli program fmt.ui_tree` | `vpath`, `file`, `selector`: string, `depth`: integer 0..64, `attrs`: key, all or none, `from`: current or vanilla | read, job | A UI file's elements or rules; a selector's matches with their paths; long lists in a file. |
| `cdkit-cli program fmt.css_probe` | `vpath`*, `select`*: string, `project`: string, `merge`: object[], `property`: string, `from`: current or vanilla | read, job | Which rules style one element, the winner per property, every loser with why. |
| `cdkit-cli program fmt.mod_validate` | `dir`*: string | read, job | A project folder's files and checks, no deploy: ok and the lines that say why. |
| `cdkit-cli program fmt.project_build` | `dir`*: string | job | A project folder built into its own build folder, no deploy: the summary and the game paths it holds. |
| `cdkit-cli program fmt.mod_list` | `roots`: string[] | read | The load order and each mod folder's `cdkit-dev.json`, mod sources under roots. Writes nothing. |
| `cdkit-cli program fmt.files_loaded` | `filter`: string, `tail`: integer | read | From the runtime's log: the files it served, every request of a traced path. |
| `cdkit-cli program fmt.file_override_set` | none | read | Answers how a game file is changed instead: there is no override in a running game. |
| `cdkit-cli program fmt.file_override_clear` | none | read | Answers how a change is taken back instead. |
| `cdkit-cli program fmt.game_status` | none | read | Whether the game runs (its process id) and the game folder, with the editor closed. |
| `cdkit-cli program fmt.game_log` | `file`: string, `tail`: integer 1..10000, `errorsOnly`: boolean, `grep`: string, `list`: boolean | read, job | The launcher log's last lines and what the log says about its run, or the list of logs. |
| `cdkit-cli program exe.rtti_find` | `filter`*: string, `limit`: integer 1..1000 | read, job | RTTI classes of the installed exe by a regular expression: TypeDescriptor rva, every vtable rva. Cached per build. |
| `cdkit-cli program exe.builds` | none | job | The exe builds kept under app data, which caches they have, and the installed one (archived when first seen). |
| `cdkit-cli program exe.string_id` | `name`: string, `id`: integer or hex | read, job | Interned string ids: name to the globals its registration writes, or a global's rva to its name. |
| `cdkit-cli program exe.strings` | `substring`: string, `regex`: string, `encoding`: ascii, utf16, both, `xrefs`: boolean, `file`: string, `max`: integer, `minLen`: integer | read, job | Strings in the exe or another PE by substring or regex, code sections too. |
| `cdkit-cli program exe.vtable_find` | `slotTargets`: rvas, `minSlots`: integer, `maxSlots`: integer, `rttiOnly`: boolean, `max`: integer | read, job | Vtables by shape, classes without RTTI too; with slotTargets the runs holding a target or a jmp thunk of one. |
| `cdkit-cli program exe.read` | `rva`*: integer or hex, `len`: integer, `as`: hex, qwords, u32, f32, string, jumptable, `count`: integer | read, job | The file bytes at an rva, typed; qwords and jump tables labelled. |
| `cdkit-cli program exe.string_xrefs` | `text`: string, `targets`: string[], `utf16`: boolean | read, job | A literal and every RIP lea/mov referencing it, with the function; several texts in one scan. |
| `cdkit-cli program exe.disasm` | `rva`: integer or hex, `function`: integer or hex, `targets`: rvas, `count`: integer 1..400 | read, job | Intel text with annotations: from an rva, a whole function, or several functions. |
| `cdkit-cli program exe.callers` | `rva`: integer or hex, `targets`: rvas, `max`: integer, `args`: boolean | read, job | Every reference to an address: branches, through thunks, RIP operands, qwords; with args what each caller passes. |
| `cdkit-cli program exe.vtable_slots` | `class`: string, `targets`: string[], `from`, `to`: integer, `touches`: offset, `calls`: rva, `vtable`: integer | read, job | A class's vtable functions; touches and calls keep the slots that use a field or reach a function. |
| `cdkit-cli program exe.insn_grep` | `pattern`: string, `field`: offset, `access`: any, read, write, `callTo`: rva, `range`, `function`, `all`: scope, `context`: integer, `max`: integer | read, job | An instruction over a range, a function or the whole exe. |
| `cdkit-cli program exe.sigs_check` | `names`: string[], `build`: string, `mods`: string[] | job | The signature registry against a build: hit counts, resolved rva, witness; a failure is named. Stored per build; labels `exe.disasm`. |
| `cdkit-cli program exe.aob_make` | `rva`*: integer or hex, `minLen`, `maxLen`: integer, `build`: string | read, job | A unique wildcarded pattern for an address; for data also a rip candidate from a code reference. |
| `cdkit-cli program exe.sigport` | `old`, `new`: string, `names`: string[], `allResolved`, `rematch`: boolean, `tag`: string, `mods`: string[] | job | Pairs two builds' functions and proposes new addresses and rungs for signatures; proposals in a file. |
| `cdkit-cli program exe.proofs_check` | `build`: string, `write`: boolean, `out`: string, `values`: boolean, `proofsDir`: string | job | The witnesses of `data/dev/proofs` on a build: which per-build tables hold, a failing one named with why; `write` keeps a layout file with those that hold. |
| `cdkit-cli program exe.schema_derive` | `table`*: string, `cls`: string, `compare`, `prefix`: boolean, `schemaFile`, `headerFile`, `bodyFile`: string | read, job | A table's layout from the exe's row deserializer, proved on the table: exact tiling of every row and a byte-identical re-encode; `compare` beside CDKit's own schema. |
| `cdkit-cli program crash.report` | `sinceMs`: integer, `context`: boolean, `exeArchive`: string, `sigsFile`: string | read, job | The newest crash dump read: exception, module, function, nearest signature, Windows events, log tails, known messages, a verdict with why (`docs/modding/crash-reports.md`). |
| `cdkit-cli program log.plugin` | `name`*: string, `list`: boolean, `run`: string, `grep`: string, `tail`: integer 1..100000, `out`: string | read, job | A plugin's log in `bin64`, split into runs, each tagged session or the player's own play. |
| `cdkit-cli program log.timeline` | `around`, `from`, `to`: string or integer, `seconds`: integer 1..86400, `sources`: array, `grep`, `actor`, `cid`: string, `tail`: integer 1..2000, `files`: array | read, job | Every log of a window on one clock, ordered and filtered; the whole view goes to a file. |
| `cdkit-cli program log.stamp` | `action`*: start, stop or status | writes app data | The detached stamper: each new `bin64` log line's arrival time, for logs without times. |
| `cdkit-cli program state.status` | none | read | The active session, the checkpoints, the journal position. |
| `cdkit-cli program state.checkpoint` | `name`*: string | writes app data | Names the journal's current position. |
| `cdkit-cli program state.rollback` | `name`*: string | **confirm** | Undoes every journaled change after a checkpoint, byte for byte; refused while the game runs and past a session's start. |
| `cdkit-cli program state.restore_vanilla` | none | **confirm** | Undoes every journaled change ever; refused while the game runs or a session is active. |
| `cdkit-cli program store.gc` | `dryRun`: boolean | writes app data, job | Lists, or deletes, the kept file copies no record can ask for. |
| `cdkit-cli program session.start` | `flightrec`: string, `flightrecRules`: object, `testSave`: string, `saveSafety`: boolean (default true), `park`: array, `parkData`: boolean, `runtime`: object, `devAsi`: boolean, `allowWrite`: boolean, `background`: boolean | **confirm**, job | By default, swaps the player's saves for test copies, journals the swap and checks/controls Steam Cloud. `saveSafety: false` uses live saves, makes no save-content backup or restore, leaves Cloud untouched and skips Cloud/sync and pending-restore checks; Steam may sync or overwrite live saves. Cannot combine with `testSave`. Still refuses with the game running, an update pending or another session marker. |
| `cdkit-cli program session.end` | none | **confirm**, job | Protected mode restores test saves; saveSafety:false leaves live-save changes in place. `savesUnchanged`, `savesDiff`, `diff`, failures, quarantine, side state and parked mods are reported. |
| `cdkit-cli program capture.game` | `crop`: object, `max`: integer 16..3840, `quality`: integer 1..100, `png`: boolean, `image`: boolean | writes app data | A picture of the running game's window with nothing injected: JPEG or PNG under the dev folder, the path and image content. |
| `cdkit-cli program session.game_start` | `timeoutSec`: integer 1..1800 | **confirm**, job | Starts the game through Steam inside a session and waits for its process; arms the crash watch. Refused with no session, a game running or an update pending. Cloud must be off in protected mode; saveSafety:false deliberately leaves it unchanged. |
| `cdkit-cli program session.game_stop` | none | **confirm**, job | Stops the game this session started; any other is left alone. |
| `cdkit-cli program session.wait_world` | `timeoutSec`: integer 1..1800, `intervalMs`: integer 100..10000, `titleActions`: array, `titleRetrySec`: integer 2..120, `settleSec`: integer 0..120 | **confirm**, job | Waits for the world by the game's log and a settled picture; can press actions at the title. |
| `cdkit-cli program ctl.status` | none | read, job | Live control recipes on the installed build: ready or off with why; which per-build tables hold. |
| `cdkit-cli program ctl.read` | `control`*: string | read, job | A recipe read in the running game: its chain, its fields. |
| `cdkit-cli program ctl.player_state` | none | read, job | The controlled character: world position, rotation, yaw and facing. |
| `cdkit-cli program ctl.world_state` | none | read, job | Not running, loading, title screen or in world, with the evidence. |
| `cdkit-cli program ctl.table_live` | `table`*: string, `keys`: array, `fields`: array, `max`: integer, `compare`: boolean | read, job | A table's rows as the game holds them in memory; against the shipped table on request. |
| `cdkit-cli program ctl.actors_near` | `radius`: number, `rows`: array, `names`: string, `max`: integer, `includeChildOnly`: boolean, `includeObjects`: boolean | read, job | The actors around the player: name, distance, bearing, relation, rendered, health. |
| `cdkit-cli program ctl.actors_watch` | `seconds`: integer, `intervalMs`: integer, `radius`: number, `names`: string | read, job | Polls the actors around the player into a result file. |
| `cdkit-cli program ctl.inventory_state` | `type`: integer, `items`: boolean, `keys`: array, `maxItems`: integer, `countOnly`: boolean, `records`: boolean, `dupes`: boolean, `category`: integer, `group`: integer or string | read, job | The player's inventories: buckets, slots, counts, duplicates. |
| `cdkit-cli program ctl.teleport` | `place`: string, `x`, `y`, `z`, `yaw`, `toleranceM`: number, `timeoutSec`: integer, `waitIdle`: boolean, `settleMs`, `idleTimeoutSec`: integer, `force`: boolean | **confirm**, job | The game's stage reload to a place or coordinates, with its refusals and the fall guard. |
| `cdkit-cli program ctl.set_time` | `hour`, `minute`, `day`, `settleMs`: integer, `read`: boolean | **confirm**, job | Sets or reads the time of day; checks the write stuck. |
| `cdkit-cli program ctl.places_list` | `kind`, `filter`: string | read | The named test spots: usable, deadly, wanted. |
| `cdkit-cli program ctl.places_import` | none | job | Places from the game's tables into app data, for this build. |
| `cdkit-cli program ctl.places_find` | `text`, `kind`: string, `near`: string or object, `radius`: number, `max`: integer, `spoilerSafe`: boolean | read | Searches the imported places. |
| `cdkit-cli program ctl.world_survey` | `place`, `kind`: string, `near`: string or object, `n`: integer, `radius`: number, `shotMax`: integer | **confirm**, job | Goes to places and records what is there. |
| `cdkit-cli program ctl.game_save` | `slot`, `downs`, `skipSaveable`, `holdMs`, `timeoutMs`, `settleMs`: integer, `allowSlot100`, `close`: boolean | **confirm**, job | Saves through the game's menus, in a session only; protected mode uses isolated saves, while saveSafety:false writes the player's live saves. |
| `cdkit-cli program ctl.game_load` | `slot`, `row`, `holdMs`, `timeoutSec`, `settleMs`: integer, `close`: boolean | **confirm**, job | Loads through the game's menus, in a session only; protected mode uses isolated saves, while saveSafety:false loads the player's live saves. |
| `cdkit-cli program ctl.kit_status` | none | **confirm**, job | The control plugin in the running game: each unit on or off with its reason. |
| `cdkit-cli program ctl.set_weather` | `rain`, `snow`, `windSpeed`, `windBlend`, `off` | **confirm**, job | Overrides the weather through the control plugin. The data side is `weather.*`. |
| `cdkit-cli program ctl.free_camera` | `on`, `x`, `y`, `z`, `yaw`, `pitch` | **confirm**, job | Places the renderer camera through the control plugin. |
| `cdkit-cli program ctl.spawn_npc` | `characterKey`, `x`, `y`, `z`, `spawnType`, `timeoutMs`, `verify`, `verifyMs`, `verifyRadiusM` | **confirm**, job | Spawns a character through the engine's own request; they do not fight. |
| `cdkit-cli program ctl.spawn_item` | `itemKey`, `count`, `timeoutMs` | **confirm**, job | Gives an item, skipping the cheat request's permission gate on purpose; by default effects use isolated save copies, while saveSafety:false can persist changes to live saves. |
| `cdkit-cli program ctl.drop_items` | `key`, `count`, `n`, `spread`, `around`, `timeoutMs` | **confirm**, job | Stages loot on the ground around the player. |
| `cdkit-cli program ctl.godmode` | `on`, `timeoutMs` | **confirm**, job | No HP damage for the player in a session; everyone else untouched. |
| `cdkit-cli program trace.system` | `systems`, `roots`, `depth`, `mode`, `stack`, `arm`, `tag`, `activate`, `load`, `ttd` | **confirm**, job | A checked hook list for the devtrace plugin; refuses packed code. |
| `cdkit-cli program trace.view` | `tag`, `jsonl` | job | A recording as a nested, named call view and Perfetto JSON. |
| `cdkit-cli program ttd.record` | `action`, `mode`, `timeoutSec`, `ringMb`, `waitSeconds` | **confirm**, job | Attaches Microsoft's time-travel recorder, elevated, to the game of a session. It records a protected process; external, and named when absent. |
| `cdkit-cli program ttd.walk` | `trace`, `focus`, `depth`, `island`, `hide`, `names`, `functions` | job | A trace as named call trees, per island. |
| `cdkit-cli program re.search` | `query`, `kinds`, `limit`, `offset` | job | What is known about the program, ranked, each hit with its source. |
| `cdkit-cli program re.lookup` | `rva`, `name`, `detailed` | job | One card of everything known about a function. |
| `cdkit-cli program scenario.list` | none | unspecified | The scenarios found; a file that does not read, with its error. |
| `cdkit-cli program scenario.run` | `file`, `vars`, `session` (`saveSafety`: boolean, default true) | **confirm**, job | One scenario with its session and teardown; pass or fail per step, the report's path. `session.saveSafety: false` uses live saves and skips save/Cloud protections for a deliberate research run. |
| `cdkit-cli program regression.run` | `filter`, `vars`, `session` (`saveSafety`: boolean, default true) | **confirm**, job | Every scenario in one session. `session.saveSafety: false` uses live saves and skips save/Cloud protections for a deliberate research run. |
| `cdkit-cli program scenario.baseline_update` | `scenario`, `name` | unspecified | The newest capture of a step as its baseline. |
| `cdkit-cli program image.probe` | `file`, `crop` | unspecified | Average colour of a region. |
| `cdkit-cli program image.diff` | `a`, `b`, `crop`, `threshold` | unspecified | Differing pixels between two pictures. |
| `cdkit-cli program image.mockup_compare` | `mockup`, `gamePng`, `tab`, `regions`, `width`, `height`, `threshold` | job | An HTML mockup next to a game screenshot: pairs, sheet, a ratio per region. |
| `cdkit-cli program flightrec.status` | none | unspecified | Is the flight recorder installed; its kept copies. |
| `cdkit-cli program flightrec.install` | `tag` | **confirm** | Installs the flight recorder, only on a person's own choice. |
| `cdkit-cli program flightrec.uninstall` | `purge` | **confirm** | Takes it out. |
| `cdkit-cli program drive.pad` | `buttons`: array, `lx`, `ly`, `rx`, `ry`, `lt`, `rt`: number, `holdMs`, `gapMs`: integer, `sequence`: array, `user`, `connectMs`: integer, `off`: boolean | **confirm**, job | Gamepad presses through a virtual XInput controller; fails if the game did not read them. |
| `cdkit-cli program ctl.ui_root_state` | `name`*: string, `max`: integer | read, job | Is a screen shown: its root class's instances, displayed by the flag rule. |
| `cdkit-cli program ctl.ui_focus` | `root`: string, `displayedOnly`: boolean, `max`: integer | read, job | The item lists and their focus, the focused one first. |
| `cdkit-cli program ctl.ui_element` | `id`*: string, `root`: string, `depth`: integer, `maxNodes`: integer | read, job | An element by markup id: flags, displayed, text, component, children. |
| `cdkit-cli program ctl.open_panel` | `panel`*: string, `waitMs`: integer | **confirm**, job | The game's own menu call for a view name, behind the session's switch; checks a panel opened. |
| `cdkit-cli program ctl.screen_list` | none | read | The screen recipes. |
| `cdkit-cli program ctl.open_screen` | `name`*: string, `closeFirst`: boolean | **confirm**, job | A screen by recipe: steps, check, retry. Never moves the player. |
| `cdkit-cli program dev.mod_reload` | `package`: string, `timeoutSec`: integer | **confirm**, job | Stop, replace the session's package, start, wait for the world. |
| `cdkit-cli program dev.ui_iterate` | `package`: string, `screen`: string, `timeoutSec`: integer | **confirm**, job | Reload, open a screen, a PNG. |
| `cdkit-cli program drive.keys` | `keys`*: string, `holdMs`: integer 0..10000, `modGapMs`: integer 0..1000, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `expectLog`: object | **confirm**, job | Keys into the game this session started, by physical position; scan-code SendInput from outside its process. |
| `cdkit-cli program drive.click` | `x`*: integer, `y`*: integer, `button`: string, `expectLog`: object | **confirm**, job | A click at client-area pixels; side buttons too. |
| `cdkit-cli program drive.wheel` | `notches`*: integer -20..20, `x`: integer, `y`: integer, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `expectLog`: object | **confirm**, job | The mouse wheel. |
| `cdkit-cli program drive.action` | `action`*: string, `binding`: string, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `modGapMs`: integer 0..1000, `expectLog`: object | **confirm**, job | The key the game binds to a named action. |
| `cdkit-cli program drive.mode` | `background`: boolean | unspecified | Background input of a session: its state, or the switch to real input and back. |
| `cdkit-cli program drive.actions_list` | `filter`: string | read, job | The game's input actions, their bindings and what drive.action would send; offline. |
| `cdkit-cli program port.update` | `mods`, `dry`, `install`, `commit` | **confirm**, job | Plan only by default; set `dry: false` to run the update. A real update requires confirmation. |
| `cdkit-cli program port.snapshot` | `label`: string, `includeMods`, `deep`: boolean, `lang`: string, `tablePack`, `exe`: boolean | job | Digests of this build (files, tables per row, UI, strings, RTTI, signatures) and its table pack, in the app data folder. |
| `cdkit-cli program port.snapshot_diff` | `from`*, `to`*: string | read, job | Two snapshots compared, or the game-update baseline against one. |
| `cdkit-cli program port.impact` | `mods` | job | What the installed build means for each mod. |
| `cdkit-cli program port.pair` | `old`, `new`, `work`, `values` | job | Values carried by two ways, with a byte check. |
| `cdkit-cli program release.package` | `name`, `dir`, `version`, `project`, `plugins`, `sideFiles`, `out`, `overwrite`, `zip` | job | A mod's release package with hashes. |
| `cdkit-cli program release.install` | `name`, `package`, `backup`, `settleSec`, `group` | **confirm**, job | Into the game folder: backup, mods deploy, plugin files, hashes; waits for a running game. |
| `cdkit-cli program release.install_status` | `name` | unspecified | The newest install, and whether its files still match. |
| `cdkit-cli program release.uninstall` | `name` | **confirm**, job | Takes it out again; the diff against before. |
| `cdkit-cli program release.cold_start` | `runs`: integer 1..5, `timeoutSec`: integer 20..600, `ready`: object, `plugins`: array | **confirm**, job | A cold start of what is installed through Steam, no session: each plugin's ready line, stopped at the title, no save loaded. |
| `cdkit-cli program session.cloud_restore` | none | **confirm**, job | Tries again to switch Steam Cloud back on after a session that could not; only with the saves as they were. |
| `cdkit-cli program session.update_guard` | none | read | Steam's pending update and auto-update setting, CDKit's update block, a pending Cloud restore. |
| `cdkit-cli program session.testsave_capture` | `name`*: string | writes app data | Copies only isolated session saves to a named test save set; unavailable with saveSafety:false. |
| `cdkit-cli program session.testsave_list` | none | read | The named test save sets. |
| `cdkit-cli program probe.status` | none | read | The in-game dev layer of a session started with devAsi: true (docs/DEV_ASI.md). Its version, the game's build stamp and size, module base, uptime, the game-thread hook's state and how the frame function was found, the queue depth. |
| `cdkit-cli program probe.rtti_vtable` | `name`*: string | read | Resolves an RTTI class in the running game to its vtable address and RVA. name: without namespace (pa:: then global is tried), a::b, or mangled. |
| `cdkit-cli program probe.objects_find` | `name`*: string, `max`: integer 1..4096, `budgetMs`: integer 1..30000 | read | Live instances of an RTTI class: a scan of private read-write memory for its vtable pointer. complete: false: the budget ran out or more than max exist. |
| `cdkit-cli program probe.object_typeof` | `addr`*: string | read | The RTTI class of the object at addr: its vtable pointer, then COL and TypeDescriptor. 404 when *addr is no vtable. |
| `cdkit-cli program probe.object_read` | `addr`*: string, `follow`: array, `layout`*: {name, off, type}[], `typeof`: boolean | read | Typed fields of a game object. follow: offsets of a pointer chain applied first. layout: {name, off, type}[], type u8 i8 u16 i16 u32 i32 u64 i64 f32 f64 ptr bool str wstr bytes:N. typeof adds the class. |
| `cdkit-cli program probe.object_explore` | `addr`*: string, `depth`: integer 0..6, `size`: integer 16..4096, `maxNodes`: integer 1..2000, `find`: number or string, `findAs`: enum | read | A read-only pointer walk from addr, breadth first up to depth: every qword classified (vtable, RTTI object, pointer into the exe, heap, vector, text, numbers); a pointer seen before ends there. find: a value (a whole number, a fraction, 0x.. or a text): every path where it stands. The full dump goes to a file named in the answer. |
| `cdkit-cli program probe.mem_read` | `addr`*: string, `len`: integer 1..4096 | read | Up to 4096 bytes of game memory, each page checked and the read guarded; hex. An unreadable range is an error, no fault. |
| `cdkit-cli program probe.aob_scan` | `pattern`*: string, `max`: integer 1..256, `where`: enum, `budgetMs`: integer 1..30000 | read | A byte pattern over the live game: ?? and nibble wildcards, gaps [a-b], a \| marker. where: image (default) or heap. budgetMs bounds it; complete says whether it covered all. |
| `cdkit-cli program probe.ping` | none | read | Runs an empty job on the game thread: its thread id and frame count, the proof that the frame hook runs. 503 no hook, 504 no frame took it within 2 s. |
| `cdkit-cli program probe.perf` | `frames`: integer 1..4096 | read | Frame times over the last frames, measured at the frame hook: avg, p50, p95, p99, max, fps. |
| `cdkit-cli program probe.log` | `tail`: integer 1..1000, `grep`: string, `module`: string | read | The dev layer's log, newest last. tail: lines (default 100). grep: an expression, module: a text the line holds; both search the last 1000. |
| `cdkit-cli program probe.mem_write` | `addr`*: string, `hex`*: string | **confirm** | Writes bytes to game memory on the game thread, data only: an executable page is refused. The answer holds the previous bytes, so another write undoes it; gone with the process. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli program probe.mem_alloc` | `size`*: integer 1..1048576 | **confirm** | Zeroed read-write memory owned by the dev layer, at most 64 live blocks: room for strings a call needs. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli program probe.mem_free` | `addr`*: string | **confirm** | Frees a block of probe.mem_alloc. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli program probe.call` | `rva`: string, `addr`: string, `args`: array, `floatArgs`: array, `allowNoPdata`: boolean, `timeoutMs`: integer 1..10000 | **confirm** | Calls a game function on the game thread under a fault guard: rva or addr, exactly one, a function start inside the game image (a 5-byte jmp thunk is followed one level; allowNoPdata accepts a leaf after padding; a mid-function address is refused). args: up to 12 hex values. floatArgs: f32s for positions 1-4, null where none. rax comes back; a fault answers 500 and the game runs on. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli program probe.dll_load` | `path`*: string, `name`: string | **confirm** | Hot-loads a dev plugin DLL into the running game: a copy under the shadow folder (the build's own file stays free), LoadLibrary, its init on the game thread (docs/DEV_ASI.md "Plugin ABI"). Behind the session's switch (allowWrite). |
| `cdkit-cli program probe.dll_unload` | `name`*: string | **confirm** | Unloads a hot-loaded plugin: its shutdown on the game thread, then FreeLibrary. A fault or a missing frame keeps it loaded and says so. |
| `cdkit-cli program probe.dll_list` | none | read | The plugins the dev layer has loaded: name, path, base, when. |
| `cdkit-cli program probe.plugin_reload` | `name`*: string, `test`: boolean, `settleMs`: integer 0..60000, `readyPattern`: string, `timeoutSec`: integer 10..900 | **confirm**, job | One call per native change in a running session, no game restart: dev.native_build, then a tracer and the plugin's previous copy out, the new DLL in, its log lines since (settleMs, or until readyPattern). A failed build answers with file:line and the game keeps the old copy. A mod's installed .asi keeps running unless the session parked it. Behind the session's switch (allowWrite). |
| `cdkit-cli program dev.native_build` | `name`*: string, `test`: boolean, `timeoutSec`: integer 10..900 | read, job | Builds a plugin: cmake --build <a mod root>\<name>\native\build, errors as file, line, code, text; its *_tests.exe run unless test: false. Mod roots: CDKIT_DEV_MOD_ROOTS. native/build must be configured. |

## Editor endpoint commands

| CLI command | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `cdkit-cli editor editor.state` | none | read | The editor's state: game folder and load state, the open project, the selection in the world view, the camera. |
| `cdkit-cli editor editor.manager.list` | none | read | List CDKit editor windows and report the MCP port and project for instances this manager started. Available only on a manager-launched editor endpoint. |
| `cdkit-cli editor editor.manager.start` | `project`: string, `game`: string, `workspace`: string, `port`: integer 1024..65535, `devTools`: boolean | edits | Start another editor with its own settings/data folder and MCP port; optionally open a project, game folder and workspace. The new editor can also manage editor instances. |
| `cdkit-cli editor editor.manager.close` | `pid`*: integer | edits | Ask a running editor window to close through its normal close path; unsaved changes can cancel. |
| `cdkit-cli editor editor.manager.open_project` | `pid`*: integer, `project`*: string | edits | Open a project in this manager or in an editor instance it started. |
| `cdkit-cli editor editor.manager.mcp_state` | `pid`*: integer | read | Read the enabled state, port, URL and game-program tool visibility of a managed editor's MCP endpoint. |
| `cdkit-cli editor editor.manager.mcp_set` | `pid`*: integer, `enabled`*: boolean, `port`*: integer 1024..65535, `devTools`*: boolean | edits | Set a managed editor's MCP state, port and game-program tool visibility. |
| `cdkit-cli editor cdkit.request` | `method`*: string, `params`: object | edits | Any request of the editor's router by method name (docs/MCP.md, "cdkit.request"), e.g. spawns.list, roads.*, git.*, settings.get. Its params as an object. Prefer a typed tool where one exists: it checks the arguments and says when the user must agree. |
| `cdkit-cli editor cli.run` | `args`*: string[], `workingDirectory`: string, `timeoutMs`: integer 0..110000, `confirm`: boolean | outside project | Start the bundled cdkit-cli.exe with an argument array (no shell). Returns a sessionId and captured combined stdout/stderr. timeoutMs (0-110000, default 30000) controls only how long this call waits; a timed-out process keeps running. Close completed or unwanted sessions with cli.end. Commands other than info, ls, verify, text-hash, world-info, row-list, prefab-uses, spawn-who, quest-check, capture (writes only its -o .png, never into the game folder) and help may write files (install/uninstall, the game folder too): by default CDKit asks in its own dialog; pass `confirm: true` only after the user approved to skip it. |
| `cdkit-cli editor cli.wait` | `sessionId`*: string, `timeoutMs`: integer 0..110000 | read | Wait for a CLI session for timeoutMs (0-110000, default 30000) and return its current output and status. Timing out does not stop the process; call cli.wait again, or use cli.end / cli.restart. |
| `cdkit-cli editor cli.status` | `sessionId`*: string | read | Return the current status and captured output of a CLI session without waiting. |
| `cdkit-cli editor cli.end` | `sessionId`*: string, `timeoutMs`: integer 0..110000 | outside project | Explicitly terminate a CLI session (a command that may write is never killed half-way: refused while it runs) and wait up to timeoutMs (0-110000, default 30000) for it to stop. If the wait times out, the session remains available for cli.wait or another cli.end call. |
| `cdkit-cli editor cli.restart` | `sessionId`*: string, `timeoutMs`: integer 0..110000 | outside project | Explicitly stop and restart a CLI session (refused while a command that may write runs) with its original arguments and working directory. timeoutMs (0-110000, default 30000) controls the wait; if it expires, call cli.restart again to continue or cli.wait to inspect it. |
| `cdkit-cli editor editor.get_state` | none | read | Read the current game, project, document, and workspace state. |
| `cdkit-cli editor api.batch` | `calls`*: {name, arguments}[] | read | Run up to 32 read-only editor API queries in one request (editor.get_state, editor.list_workspaces, project.list_files, document.list, ui.list_docks, world.camera.get, filesystem.get_selection). Results are snapshots. |
| `cdkit-cli editor jobs.wait` | `jobId`*: string, `timeoutMs`: integer 0..110000 | read | Wait up to timeoutMs (0-110000, default 30000) for a job a long-running tool returned (its jobId) and return its state: running, or done with ok and result / error. Timing out does not stop the job. |
| `cdkit-cli editor jobs.status` | `jobId`*: string | read | A job's state without waiting (running, or done with ok and result / error). |
| `cdkit-cli editor jobs.list` | none | read | The MCP jobs of this editor session (the last 64): id, tool, running, ok. |
| `cdkit-cli editor tasks.list` | none | read | The editor's running background tasks (status bar: imports, builds, game checks, searches) with id, title and progress. |
| `cdkit-cli editor tasks.cancel` | `id`*: integer 1.. | edits | Ask a running editor task (tasks.list id) to stop; answers whether it was found. A cancelled tool's job ends with the error Cancelled. |
| `cdkit-cli editor mods.list` | none | read | The mod load order (first entry wins): each source with name, group, version, kind (project \\| cdpkg), enabled, state (installed \\| changed \\| not-installed \\| disabled \\| missing), previous (kept older packages: mods.revert can undo an update); the conflict choices; whether the runtime is installed, the game runs and the game changed since the install. |
| `cdkit-cli editor mods.details` | `source`*: string | read | A mod package's or project folder's details: name, group, version, author, description, game build it was made for (gameMatch), readme, file counts. |
| `cdkit-cli editor mods.enable` | `source`: string, `group`: string, `confirm`*: boolean | outside project, confirm | Enable one mod in the load order (by source or group). Writes the load order in the game folder (bin64/CDKit): confirm: true. The game uses it at its next start. |
| `cdkit-cli editor mods.disable` | `source`: string, `group`: string, `confirm`*: boolean | outside project, confirm | Disable one mod in the load order (it stays listed; nothing is deleted). Writes the load order in the game folder: confirm: true. |
| `cdkit-cli editor mods.disable_all` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Disable every mod in the load order (the game reads only its own files at its next start). Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.move` | `source`: string, `group`: string, `to`*: integer 0.., `confirm`*: boolean | outside project, confirm | Move a mod to position `to` (0 = first = highest priority; clamped to the list). Writes the load order in the game folder: confirm: true. |
| `cdkit-cli editor mods.sort` | `confirm`*: boolean | outside project, confirm | Sort the load order by the sources' file or folder names (case-insensitive), as the dialog's Sort by name and cdkit-cli mods sort. Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.remove` | `source`: string, `group`: string, `confirm`*: boolean | outside project, confirm | Take a mod out of the load order (its files stay on disk). Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.add_folder` | `folder`*: string, `confirm`*: boolean | outside project, confirm | Add a CDKit project folder to the load order (enabled, at the end; one already listed keeps its place). Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.import` | `file`*: string, `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Import a mod package (.cdpkg or its .zip) into the mod library beside the runtime and put it into the load order (a mod of the same group is replaced where it stands, else appended enabled). Writes the game folder: confirm: true. Long: may answer with a jobId. |
| `cdkit-cli editor mods.update` | `file`*: string, `group`*: string, `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Update an installed mod from a newer package: the package's group must be `group`; the older package is kept, so mods.revert undoes the update. Writes the game folder: confirm: true. Long: may answer with a jobId. |
| `cdkit-cli editor mods.revert` | `group`*: string, `confirm`*: boolean | outside project, confirm | Undo a mod update: the kept older package of `group` becomes the active one again (calling it again redoes the update). Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.conflicts` | `waitMs`: integer 0..110000 | read, job | Plan the current load order: which mods are built and every conflict (id, kind, severity blocking \\| choice \\| info, path, mods, winner, chosen). Read-only; reads every enabled mod, so it may answer with a jobId. |
| `cdkit-cli editor mods.choose` | `id`*: string, `winner`*: string, `confirm`*: boolean | outside project, confirm | Choose the winner of a `choice` conflict (mods.conflicts id; winner: one of its mods; the first-listed mod drops the choice). Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.deploy` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Save the load order and install the matching CDKit runtime (cdkit.asi) into the game's bin64; the runtime builds the mods at the next game start. This is how a project gets into the game: add it (mods.add_folder) and deploy. Refused while the game runs or world edits are unsaved; answers blocked: true with the conflicts when one blocks. Writes the game folder: confirm: true. |
| `cdkit-cli editor mods.install_runtime` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Install or update only the CDKit runtime (cdkit.asi) in the game's bin64. Refused while the game runs. Writes the game folder: confirm: true. |
| `cdkit-cli editor project.list_files` | none | read | List game paths changed by the open mod project. |
| `cdkit-cli editor project.import_selected` | `targetDirectory`: string | edits | Import files from the last user-selected files or folder into the open project, preserving a selected folder's relative paths. |
| `cdkit-cli editor project.overview` | none | read | The open project's status line: pack group, changed / added file counts, whether it is installed (installed \\| outdated \\| not installed) and the runtime state. null without a project. |
| `cdkit-cli editor project.publish_info` | none | read | What publishing the open project would write: name, group, version, author, description, readme, screenshots, game build, default output folder and file name. |
| `cdkit-cli editor project.publish` | `out`*: string, `zip`: boolean, `screenshots`: string[], `waitMs`: integer 0..110000 | outside project, job | Publish the open project as <group>-<version>.cdpkg (and a .zip for mod sites) into the folder `out` (never the game folder; refused while world edits are unsaved). Long: may answer with a jobId; tasks.cancel stops it. |
| `cdkit-cli editor project.undo_list` | none | read | The open project's undo steps, oldest first ({id, label, scope, undone}): NPC, gimmick, AI chart, file removal and other project edits. |
| `cdkit-cli editor project.undo` | `id`*: integer | edits | Take a project undo step back (its id from project.undo_list or a tool's `undo` answer), while its files are as it left them. |
| `cdkit-cli editor project.redo` | `id`*: integer | edits | Do an undone project step again (its id). |
| `cdkit-cli editor game_update.status` | `waitMs`: integer 0..110000 | read, job | Whether the installed game changed since the recorded baseline: state same \\| changed \\| recorded, the changed fields, installed and baseline builds. The first call for a game folder records the baseline (minutes): may answer with a jobId. |
| `cdkit-cli editor game_update.check` | `deep`: boolean, `projects`: string[], `waitMs`: integer 0..110000 | read, job | Check what a game update broke: the CDKit areas (ok \\| changed \\| broken) and, for each project root in `projects` (editor.state's projectDirectory), its files the update changed, moved or removed. deep: every build check (minutes). Read-only. Long: may answer with a jobId; tasks.cancel stops it. |
| `cdkit-cli editor game_update.accept` | `projects`: string[], `waitMs`: integer 0..110000 | edits, job | Record the installed game build as the new baseline (after the check, once the projects are fixed); also checks `projects`. Writes CDKit's app data only. Long: may answer with a jobId. |
| `cdkit-cli editor game.check_files` | `waitMs`: integer 0..110000 | read, job | The game files mod installs changed, against their restore lists (a game update replacing one): issues with kind, group, path, repairable. Read-only. |
| `cdkit-cli editor play.status` | none | read | Play mode: the World Builder plugin, its HTTP API, whether the game runs. |
| `cdkit-cli editor game.state` | none | read | The game folder, its bin64 and whether Crimson Desert runs. |
| `cdkit-cli editor play.scene` | `source`: world \\| level \\| prefab, `doc`: string, `path`: string, `around`: boolean | read | What play mode would start (source world \\| level \\| prefab, path, around): levels, sectors, objects, the project and whether it has unsaved edits. |
| `cdkit-cli editor play.start` | `source`: world \\| level \\| prefab, `doc`: string, `path`: string, `around`: boolean, `install`: boolean, `isolate`: boolean, `restart`: boolean, `uninstallAfter`: boolean, `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Start the game in play mode at the scene (install: the open project's changes first, default true; isolate: only the scene, default true; restart: quit a running game first; uninstallAfter). Writes the game folder (runtime, project registration) and starts the game: confirm: true. Long: may answer with a jobId. |
| `cdkit-cli editor play.stop` | `confirm`*: boolean | outside project, confirm | Ask the game in play mode to quit (through the World Builder plugin). Stops the game: confirm: true. |
| `cdkit-cli editor game.start` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Start Crimson Desert normally with the installed mods (installs the CDKit runtime into bin64 first). Writes the game folder and starts the game: confirm: true. |
| `cdkit-cli editor game.end` | `confirm`*: boolean | outside project, confirm | End every running CrimsonDesert.exe at once (unsaved game progress is lost). Stops the game: confirm: true. |
| `cdkit-cli editor search.global` | `query`: string, `kinds`: string[], `scope`: {table, path, types, keys}, `includeAll`: boolean, `limit`: integer 1..10000, `translatedQueries`: string[] | read | The editor's global search: entities (quest, item, npc, shop, drops, knowledge, tableRow, table), files (file, directory, projectFile, stringFile), world (prefab, treeAsset, level, place). kinds narrows it (all matches then), scope narrows to a table, a path prefix, file types or keys; an unfiltered search returns the best 10000 and total. pending lists index parts still being built (ask again). Open a hit with search.open. |
| `cdkit-cli editor search.open` | `kind`*: string, `key`*: string, `name`: string, `x`: number, `z`: number | edits | Open a search hit as the editor does on a click: an entity as its tab, a file as a document, a place by flying the world camera there, a level as its 3D document. Pass the hit's kind and key (and x / z for a place). |
| `cdkit-cli editor search.references` | `table`: string, `key`: string, `prefab`: string | read | What uses an entity ("Used by"): a table row (table + numeric key) or a prefab path. pending: the index is still being built (ask again). |
| `cdkit-cli editor search.refresh` | `game`: boolean | edits | Rebuild the search index in the background (game: also the game's segments, else only the project's). |
| `cdkit-cli editor tables.list` | none | read | The data tables with a schema (iteminfo, characterinfo, storeinfo, skill, questinfo ...). |
| `cdkit-cli editor tables.open` | `table`*: string | read | Decodes a table (once; answers ready:false until done, ask again). |
| `cdkit-cli editor tables.rows` | `table`*: string, `text`: string, `sort`: integer, `desc`: boolean, `offset`: integer, `count`: integer | read | Rows of an opened table: filtered by text (key, names, any value), sorted by field index (-1 key, -2 name), a page from offset. |
| `cdkit-cli editor tables.row` | `table`*: string, `key`*: string | read | One row's editable leaves (path, field, type, text). |
| `cdkit-cli editor tables.set` | `table`*: string, `key`*: string, `leaf`*: string, `value`*: string | edits | Sets one leaf of a row (checked by applying the whole patch) and saves it into the project. |
| `cdkit-cli editor tables.undo` | `table`*: string | edits | Takes the table's last edit back. |
| `cdkit-cli editor tables.redo` | `table`*: string | edits | Does the table's last undone edit again. |
| `cdkit-cli editor texts.languages` | none | read | The string tables' languages (eng, ger, fre ...). |
| `cdkit-cli editor texts.files` | `lang`: string | read | The string table files of a language. |
| `cdkit-cli editor texts.rows` | `lang`: string, `stem`*: string, `compare`: string, `text`: string, `offset`: integer, `count`: integer | read | Entries of a string table: filtered by key or text (also in a compare language), a page from offset. |
| `cdkit-cli editor texts.set` | `lang`: string, `stem`*: string, `key`*: string, `value`*: string | edits | Replaces a text (or adds a key) and saves it into the project. |
| `cdkit-cli editor quests.list` | `by`: string | read | The chapters with their quests (ready:false while the quest catalog is read); by story\\|region\\|faction\\|group: the quest navigator's tree from the quests' data (kind, chapter, region, faction). |
| `cdkit-cli editor quests.read` | `quest`*: integer | read | One quest as the designer shows it: texts, objectives in play order with links, givers and rewards, conditions. |
| `cdkit-cli editor quests.edit` | `op`*: string, `quest`: integer | edits | A quest designer edit, pending until quests.save: op setText\\|addObjective\\|removeObjective\\|moveObjective\\|setStart\\|addLink\\|removeLink\\|setGiver\\|addReward\\|setReward\\|removeReward\\|setCondition\\|linkQuests\\|setGroup\\|newQuest\\|duplicateQuest (title)\\|deleteQuest (a quest the project added)\\|deleteQuests (quests: several the project added, one undo step) with that op's fields (see host/quests.cpp). |
| `cdkit-cli editor quests.save` | none | edits | Writes the pending quest edits into the project. |
| `cdkit-cli editor quests.undo` | none | edits | Takes the last quest edit back. |
| `cdkit-cli editor quests.changes` | `quest`*: integer | read | What the project changes for a quest. |
| `cdkit-cli editor letters.list` | none | read | The project's readable letters and where they lie. |
| `cdkit-cli editor letters.write` | `key`: string, `internal`*: string, `from`: string, `look`: string, `kind`: string, `icon`: string, `mapPin`: string, `price`: integer, `knowledge`: string, `pageKnowledge`: string[], `pagePictures`: string[], `titles`: object, `descriptions`: object, `pages`: object[], `texts`: object | edits | Writes a letter (new: empty key) with titles, descriptions and pages (texts per language, "*": every other). Empty from: an own letter of look / kind (readable item keys from letters.choices), icon / mapPin (stringinfo keys), price and knowledge ("", a knowledgeinfo key or "new"); from = a readable game item: a copy of it. |
| `cdkit-cli editor letters.choices` | none | read | What an own letter is made of: the game's readable looks, kinds, icons, map pins and knowledge ({ready:false} while read). |
| `cdkit-cli editor npcs.list` | none | read | The NPC editor's choices: the project's NPCs (npcs: key, internal, name, appearance, added) and what an NPC can use (characters, items, factions, groups, allies, imported models). |
| `cdkit-cli editor npcs.read` | `key`*: string, `game`: boolean | read | One NPC as the NPC editor shows it: names, appearance, behavesLike, faction, groups, loot, equipment, stats, reactions, senses. game: the game's character, ignoring the project. |
| `cdkit-cli editor npcs.save` | `spec`*: object | edits | Write an NPC into the project: spec as npcs.read answers it, edited (name, behavesLike and appearance or looksLike required; stats only when stats.editable). Answers key and notes. |
| `cdkit-cli editor npcs.remove` | `keys`*: string[], `name`: string | edits | Remove NPCs the project added (keys; all or none), one project undo step. |
| `cdkit-cli editor npcs.ai` | `behaviour`*: string, `key`: string | read | The AI chart tree an NPC uses (its own copy, else its behavesLike character's): chart, own, and the top nodes (kind, text, expandable, chart, type, index, container, position). |
| `cdkit-cli editor npcs.ai_children` | `kind`*: integer 0..5, `chart`*: integer, `type`*: integer, `index`*: integer | read | A node's children in the AI chart tree (kind, chart, type, index from an npcs.ai node). Call npcs.ai first. |
| `cdkit-cli editor npcs.ai_fields` | `type`*: integer, `index`*: integer | read | An AI chart node's editable fields (kind, owner, label, value, shared) by its type and index. |
| `cdkit-cli editor npcs.ai_edit` | `op`*: set \\| add \\| remove, `type`: integer, `index`: integer, `field`: integer 0.., `value`: string, `container`: integer, `like`: integer, `position`: integer 0.. | edits | Edit the project's AI chart (aichart.pai), one project undo step: op set (type, index, field: npcs.ai_fields index, value), add (container, like: the index copied, position), remove (container, position). |
| `cdkit-cli editor npcs.ai_own` | `key`*: string, `name`: string | edits | Give an NPC its own copy of the AI chart it uses (then npcs.ai_edit changes only it). |
| `cdkit-cli editor charts.list` | none | read | The action chart packages (.paac / .paacdesc) of the game (paths) and those the project ships (project). |
| `cdkit-cli editor charts.package` | `path`*: string | read | One action chart package: states with their branches (target, condition), clips (animation, reference, duration), blendings, speed, pending edits (modified, undo, redo), editable. |
| `cdkit-cli editor charts.description` | `path`*: string | read | A .paacdesc's entries (name, file, slot, subs). |
| `cdkit-cli editor charts.edit` | `path`*: string, `op`*: clip \\| speed \\| prefix \\| addState \\| addTransition \\| removeTransition \\| import, `clip`: integer 0.., `field`: animation \\| reference \\| duration, `value`: string, `rate`: number, `from`: string or integer, `to`: string, `name`: string, `like`: integer, `animation`: string, `duration`: number, `index`: integer 0.., `file`: string | edits | An action chart edit, pending until charts.save (charts.undo / redo / discard): op clip (clip, field animation \\| reference \\| duration, value), speed (rate), prefix (from, to), addState (name, like: state hash, animation, duration), addTransition (from: state hash, to: state name or #hash), removeTransition (from, index), import (file: a clip table TSV). Needs a project. |
| `cdkit-cli editor charts.save` | `path`*: string | edits | Write a package's pending edits into the project. |
| `cdkit-cli editor charts.undo` | `path`*: string | edits | Take a package's last pending edit back. |
| `cdkit-cli editor charts.redo` | `path`*: string | edits | Do a package's last undone edit again. |
| `cdkit-cli editor charts.discard` | `path`*: string | edits | Drop a package's pending edits. |
| `cdkit-cli editor charts.references` | `motion`*: string, `waitMs`: integer 0..110000 | read, job | Which action chart packages use a motion clip (character/motion path). Parses every package: may answer with a jobId. |
| `cdkit-cli editor gimmicks.sources` | `filter`: string, `limit`: integer 1..2000 | read | Game gimmicks (interactive objects) whose name holds filter: key, name, prefab, xml. |
| `cdkit-cli editor gimmicks.clones` | none | read | The project's own gimmicks (copies of game ones): key, name, prefab, sourceKey, edited. |
| `cdkit-cli editor gimmicks.view` | `key`*: string | read | A gimmick's state chart: states (attributes, frames, branches, end time, inherit), templates, events. |
| `cdkit-cli editor gimmicks.new` | `source`*: string, `name`*: string | edits | Copy a game gimmick (source: key or name) as the project's own gimmick `name` with its prefab; one project undo step. |
| `cdkit-cli editor gimmicks.edit` | `key`*: string, `name`: string, `kind`*: addState \\| removeState \\| endFrame \\| inherit \\| addBranch \\| removeBranch \\| addFrame \\| removeFrame \\| stateAttribute, `state`: string, `endFrame`: string, `event`: string, `execute`: string, `condition`: string, `targetCondition`: string, `inherit`: boolean, `index`: integer, `attributes`: object | edits | Edit an own gimmick's chart, one project undo step: kind addState (state, endFrame), removeState (state), endFrame (state, endFrame), inherit (state, inherit), addBranch (state, event, execute: destination state, condition, targetCondition), removeBranch (state, index), addFrame (state, attributes), removeFrame (state, index), stateAttribute (state, attributes {name: value}). |
| `cdkit-cli editor gimmicks.remove` | `key`*: string, `name`: string, `prefab`: string | edits | Remove an own gimmick (its rows and prefab), one project undo step. |
| `cdkit-cli editor weather.list` | none | read | The weather stages (key, name, chance, repeat, reset, regions, times, condition) and the weather presets (paths). |
| `cdkit-cli editor weather.open` | `target`*: string | read | A weather stage (key or name), sequence or preset (game path): its blocks with every value (type, label, meaning, range, stored, text), tracks with keys, sections, loops, duration. |
| `cdkit-cli editor weather.set` | `path`*: string, `block`: string, `field`: string, `value`: string, `loops`: integer 0.., `track`: integer 0.., `key`: integer 0.. | edits | Set a weather value in the project: path plus either block, field ("Class._member") and value; or loops; or track, key and value. |
| `cdkit-cli editor weather.stage` | `stage`*: string, `what`*: chance \\| repeat \\| reset \\| time \\| regions \\| exclude \\| condition, `percent`: number 0..100, `values`: integer[], `text`: string | edits | Set a weather stage's rule: what chance (percent 0-100), repeat / reset (values: seconds, -1 none), time (values: begin, end, change), regions / exclude (values: region keys), condition (text: an expression). |
| `cdkit-cli editor weather.new` | `name`*: string, `like`*: string | edits | A new weather preset `name` copied from a random weather stage (like: key or name); answers its key. |
| `cdkit-cli editor save.scan` | none | read | The game's save files (%LOCALAPPDATA%/Pearl Abyss/CD/save/**/save.save): path, profile, slot, autosave, modified, version, authenticated. |
| `cdkit-cli editor save.open` | `path`*: string | edits | Open a scanned save (its path from save.scan) in the save editor; answers its summary. Unsaved edits of a save open before are dropped. |
| `cdkit-cli editor save.summary` | none | read | The open save: path, version, block and type counts, authenticated, changed. |
| `cdkit-cli editor save.blocks` | `offset`: integer 0.., `limit`: integer 1..500 | read | A page of the open save's blocks (index, type, fieldCount, size). |
| `cdkit-cli editor save.fields` | `block`*: integer 0.., `offset`: integer 0.., `limit`: integer 1..500 | read | A page of a block's fields (index, path, name, type, editable, value). |
| `cdkit-cli editor save.lists` | none | read | The open save's editable lists (inventory, pets, mercenaries ...): block, field, path, count. |
| `cdkit-cli editor save.list_entries` | `block`*: integer 0.., `field`*: integer 0.., `query`: string, `deep`: integer, `offset`: integer 0.., `limit`: integer 1..100 | read | A page of a list's entries with their fields (block, field from save.lists; query filters; deep includes nested fields). |
| `cdkit-cli editor save.search` | `query`: string, `category`: "" \\| quest \\| inventory \\| affinity \\| pets \\| mercenaries | read | Fields of the open save matching query, optionally in a category (quest \\| inventory \\| affinity \\| pets \\| mercenaries); at most 500. |
| `cdkit-cli editor save.quest_states` | none | read | The open save's quest states (key, name, state, completed, mission and stage counts); ready:false while the quest tables load. |
| `cdkit-cli editor save.set_field` | `block`*: integer 0.., `field`*: integer 0.., `value`*: string, `label`: string | edits | Set a scalar field of the open save (block, field index, value as text); in memory until save.write, undoable with save.undo. |
| `cdkit-cli editor save.undo` | none | edits | Take the open save's last edit back. |
| `cdkit-cli editor save.redo` | none | edits | Do the open save's last undone edit again. |
| `cdkit-cli editor save.history` | none | read | The open save's edit history (canUndo, canRedo, steps). |
| `cdkit-cli editor save.write` | `confirm`*: boolean | outside project, confirm | Overwrite the open save file with the edits (the user's game save, outside the project; the game must not be running). Ask the user first: confirm: true. |
| `cdkit-cli editor save.close` | none | edits | Close the open save, dropping unwritten edits. |
| `cdkit-cli editor files.search` | `text`*: string, `limit`: integer | read | Game and project files whose path contains a text; optionally provide a result limit. |
| `cdkit-cli editor files.read` | `path`*: string, `offset`: integer, `length`: integer, `project`: boolean | read | Bytes of a game file (base64), a page at a time: offset, length (at most 1 MiB); project: the project's version. |
| `cdkit-cli editor level.place` | `prefab`*: string, `x`: number, `y`: number, `z`: number | edits | Places a prefab (game path object/.../x.prefab) or tree (.pat) into the world at x, y, z (else the view's centre), one undo step. |
| `cdkit-cli editor view.goTo` | `x`*: number, `z`*: number, `distance`: number | edits | Moves the world view's camera to look at world x, z from a distance in metres. |
| `cdkit-cli editor model.open` | `path`*: string | edits | Shows a mesh, prefab or character mesh in the Model panel (read on a worker; model.info says when). |
| `cdkit-cli editor model.info` | none | read | What the Model panel shows: size, counts, parts, a character's skeleton, motion count and the motion playing. |
| `cdkit-cli editor model.motions` | `filter`: string, `offset`: integer, `limit`: integer | read | A page of the Model panel character's motions whose file name holds every word of filter. |
| `cdkit-cli editor filesystem.choose_file` | `multiple`: boolean, `filter`: string | edits | Open CDKit's own file picker (a page dialog) so its controls can be inspected and operated with UI tools (targets mcp:picker.*). The chosen paths stay inside the picker until accepted. |
| `cdkit-cli editor filesystem.choose_folder` | none | edits | Open CDKit's own folder picker. The chosen folder supplies a default location for listing, import, or export; other explicit paths remain available. |
| `cdkit-cli editor filesystem.get_selection` | none | read | Read the last file or folder selection made in CDKit's picker. |
| `cdkit-cli editor filesystem.list_directory` | `path`: string, `recursive`: boolean, `limit`: integer 1..1000 | read | List files in any supplied directory path; when omitted, use the current CDKit file-picker location. |
| `cdkit-cli editor assets.export` | `gamePaths`*: string[], `destinationDirectory`: string | edits | Batch-export up to 1000 game virtual paths to a supplied destination directory (never the game folder). If omitted, CDKit opens its own folder picker. Project versions are exported when present; DDS files are expanded. |
| `cdkit-cli editor world.camera.get` | none | read | Read the active world or level view's camera: target on the ground in world metres, sector, yaw / pitch in degrees, distance. |
| `cdkit-cli editor world.camera.set` | `target`*: number[], `distance`: number, `yaw`: number, `pitch`: number, `snapToGround`: boolean | edits | Set the active view's camera from a world target; snapToGround puts the target on the terrain. |
| `cdkit-cli editor world.camera.pan` | `delta`*: number[] | edits | Move the active camera by a world-space x,y,z offset, without keyboard navigation. |
| `cdkit-cli editor world.camera.orbit` | `yaw`*: number, `pitch`*: number, `distance`: number | edits | Set camera yaw and pitch in degrees around its current target. |
| `cdkit-cli editor world.camera.zoom` | `distance`: number, `factor`: number | edits | Zoom the active camera to a distance or by a scale factor. |
| `cdkit-cli editor world.camera.frame` | `selectionOnly`: boolean | edits | Frame the current selection or all loaded objects in the active 3D view. |
| `cdkit-cli editor editor.list_workspaces` | none | read | List named editor workspaces. |
| `cdkit-cli editor ui.inspect` | `query`: string, `includeHidden`: boolean, `limit`: integer 1..500 | read | Inspect visible CDKit controls, menu actions, dock panels and workspaces. Returns handles (ui:n, short-lived) and stable addresses (panel:, menu:, workspace:, name:) with accessible labels, state and values; no screen coordinates. |
| `cdkit-cli editor ui.invoke` | `target`*: string | edits | Schedule a click on a discovered button, tab, menu action, panel or workspace inside CDKit and return immediately, so dialogs it opens can then be inspected and controlled. The target is highlighted first. |
| `cdkit-cli editor ui.set_value` | `target`*: string, `value`*: string or number or integer or boolean | edits | Change a discovered text, number, slider, checkbox, select or text editor control inside CDKit (or a checkable menu action). The target is highlighted first. |
| `cdkit-cli editor ui.send_keys` | `target`*: string, `keys`*: string[] | edits | Send named key presses (ENTER, TAB, ESC, BACKSPACE, DELETE, UP, DOWN, LEFT, RIGHT, HOME, END, PAGEUP, PAGEDOWN, SPACE, letters, digits, F1-F12, with Ctrl+ / Shift+ / Alt+) to the specified CDKit control; no system focus, mouse or other application is used. |
| `cdkit-cli editor ui.press_shortcut` | `shortcut`*: string, `target`: string | edits | Trigger a CDKit keyboard shortcut (Ctrl+1 ... Ctrl+9, Ctrl+0, Ctrl+Shift+F, Ctrl+S, F5, F12 ...), optionally at a target control. |
| `cdkit-cli editor editor.set_workspace` | `name`*: start \\| world \\| project \\| files \\| prefabs \\| models \\| 3d-models \\| bodies \\| action-charts \\| data \\| texts \\| quests \\| knowledge \\| items \\| shops \\| npcs \\| characters \\| clothing \\| drops \\| spawns | edits | Switch the visible editor workspace and highlight its toolbar button. |
| `cdkit-cli editor editor.set_panel_visible` | `id`*: string, `visible`*: boolean | edits | Show or hide (close) a named dock panel (its id such as files, outliner, quests, or its title) and highlight it. |
| `cdkit-cli editor editor.send_text` | `target`*: string, `text`*: string | edits | Insert text at the cursor of a specified CDKit text field or text editor without using system keyboard focus. |
| `cdkit-cli editor ui.get_tabs` | `target`: string | read | Read tab labels and the selected tab of a dock group (group:<panel>, panel:<id>) or a tab bar inside a panel; without a target the document area's group. |
| `cdkit-cli editor ui.activate_tab` | `target`*: string, `index`*: integer | edits | Activate and highlight a tab by index without moving the system mouse or keyboard focus. |
| `cdkit-cli editor ui.list_docks` | none | read | List every dock panel, its visibility state, and its group's tabs. |
| `cdkit-cli editor ui.get_items` | `target`*: string, `offset`: integer, `limit`: integer 1..100, `thumbnails`: boolean | read | Read the rows of a list, tree, or table in a panel (the rows the page has drawn: scroll for more), with thumbnails where they are pictures. |
| `cdkit-cli editor ui.select_item` | `target`*: string, `row`*: integer | edits | Select, scroll to, and highlight a row of a CDKit list, tree, or table by its row index (as ui.get_items counts). |
| `cdkit-cli editor ui.activate_item` | `target`*: string, `row`*: integer | edits | Select and highlight a row, then activate it (a double click: opens it). |
| `cdkit-cli editor ui.scroll` | `target`*: string, `delta`*: integer | edits | Scroll and highlight a named CDKit view by delta pixels without moving the mouse or taking focus. |
| `cdkit-cli editor ui.capture` | `target`: string, `width`: integer 64..1600, `height`: integer 64..1200 | read | Capture the editor window (page and native 3D views) as PNG; target view / panel:world / panel:level:... gives the 3D renderer's image (width, height: a fixed-size shot), any other target the window cut to that control. |
| `cdkit-cli editor ui.batch` | `steps`*: {name, arguments}[] | edits | Run a short sequence of non-modal UI changes and navigation (ui.set_value, ui.scroll, ui.select_item, ui.activate_tab) in one call. Stops on the first error. |
| `cdkit-cli editor document.list` | none | read | List open document tabs with paths, modified state, and active content tab. |
| `cdkit-cli editor document.read_text` | `target`: string, `offset`: integer, `length`: integer 1..100000 | read | Read a bounded segment of the text or JSON editor of an open document (target panel:file:<path>, else the active document). |
| `cdkit-cli editor document.replace_text` | `target`*: string, `text`*: string | edits | Replace the text editor contents of an open document (unsaved until the document is saved, as typing). |
| `cdkit-cli editor document.read_hex` | `target`: string, `offset`*: integer, `length`*: integer 1..4096 | read | Read a bounded range of an open document's bytes (the project's version when it has one). |
| `cdkit-cli editor document.write_hex` | `target`*: string, `offset`*: integer, `hex`*: string | edits | Write bytes at an offset of an open document, saved as the project's full copy of the file (the file keeps its length). An open project is required. |
| `cdkit-cli editor dev.status` | none | read | The dev service: process id (the same while it lives), port, start time, tool groups, jobs, the game folder and whether the game runs, the active session. |
| `cdkit-cli editor dev.help` | `topic`: string | read | Start here in a new session: workflows, every tool by group, where to look things up. topic narrows it: a workflow name, a group name or "docs". |
| `cdkit-cli editor fmt.archive_find` | `pattern`*: string, `limit`: integer 1..1000 | read, job | Game files by a regular expression over their path: vpath, group, size, stored size, flags; total counts every match. |
| `cdkit-cli editor fmt.archive_extract` | `vpath`*: string, `out`: string, `plain`: boolean | job | One game file to a local file (exact path only; never into the game folder). plain: a texture as an ordinary DDS. |
| `cdkit-cli editor fmt.strings_find` | `text`*: string, `lang`: string, `limit`: integer 1..1000 | read, job | Localized text holding a substring: table, key, text; total counts every match. |
| `cdkit-cli editor fmt.strings_export` | `table`*: string, `lang`: string, `only`: string | job | One string table as TSV to a file (`cdkit-cli text-tsv`). |
| `cdkit-cli editor fmt.table_list` | `filter`: string | read, job | The data tables: name, rows, schema class. |
| `cdkit-cli editor fmt.table_rows` | `table`*: string, `keys`: array, `names`: string[], `fields`: string[], `lang`: string, `all`, `conditions`: boolean, `from`, `fromSchemas`: string | read, job | Rows decoded by CDKit's schema, field by field: the bits as `value`, a labelled `guess` beside them where the schema gives only a width, `empty`, `_conditions` as text; with no keys or names the row list; `all`: every row's fields in a file, the rows the schema does not read named; `from`: vanilla, current or a folder. |
| `cdkit-cli editor fmt.table_diff` | `table`*: string, `from`, `to`, `fromSchemas`, `toSchemas`, `project`: string, `recordA`, `recordB`: string or integer | read, job | Two copies of a table, field by field: changed, added, removed rows, each value before and after, every row not compared with why; or two rows of one copy. |
| `cdkit-cli editor fmt.table_patch` | `table`*: string, `intents`*: object[], `project`: string | read, job | A dry run of edits, nothing written: before and after per edit, every edit that does not apply with why. |
| `cdkit-cli editor fmt.texture_to_png` | `vpath`, `file`: string, `from`: current or vanilla, `max`: integer 16..4096, `mip`: integer, `alpha`: checker, keep or ignore, `sprite`: string | job | A .dds or a UI atlas picture as a PNG file: path, size, source format, mip. |
| `cdkit-cli editor fmt.mesh_preview` | `vpath`, `file`: string, `from`: current or vanilla, `lod`: integer 0..7, `size`: integer 64..2048, `views`: string[], `textured`: boolean | job | A mesh's flat-shaded views as a PNG file, its counts, bounds and a colour legend; `textured` or a prefab: one textured picture. |
| `cdkit-cli editor fmt.asset_read` | `vpath`, `file`: string, `from`: current or vanilla, `select`: string, `depth`: integer 0..64, `offsets`, `prove`, `names`: boolean | read, job | A reflection asset as lines of path, type, value and byte offset; long lists in a file. |
| `cdkit-cli editor fmt.asset_find` | `pattern`*, `field`*: string, `value`: string, number or boolean, `max`: integer 1..5000, `from`: current or vanilla | read, job | Values across reflection assets: path, value, byte offset per hit. |
| `cdkit-cli editor dev.archive_diff` | `vpath`*: string, `from`, `to`: vanilla, current or a folder, `context`: integer 0..20, `maxLines`: integer 10..5000 | read, job | One game file between two sources: a unified diff, or sizes and the first differing byte. |
| `cdkit-cli editor fmt.ui_tree` | `vpath`, `file`, `selector`: string, `depth`: integer 0..64, `attrs`: key, all or none, `from`: current or vanilla | read, job | A UI file's elements or rules; a selector's matches with their paths; long lists in a file. |
| `cdkit-cli editor fmt.css_probe` | `vpath`*, `select`*: string, `project`: string, `merge`: object[], `property`: string, `from`: current or vanilla | read, job | Which rules style one element, the winner per property, every loser with why. |
| `cdkit-cli editor fmt.mod_validate` | `dir`*: string | read, job | A project folder's files and checks, no deploy: ok and the lines that say why. |
| `cdkit-cli editor fmt.project_build` | `dir`*: string | job | A project folder built into its own build folder, no deploy: the summary and the game paths it holds. |
| `cdkit-cli editor fmt.mod_list` | `roots`: string[] | read | The load order and each mod folder's `cdkit-dev.json`, mod sources under roots. Writes nothing. |
| `cdkit-cli editor fmt.files_loaded` | `filter`: string, `tail`: integer | read | From the runtime's log: the files it served, every request of a traced path. |
| `cdkit-cli editor fmt.file_override_set` | none | read | Answers how a game file is changed instead: there is no override in a running game. |
| `cdkit-cli editor fmt.file_override_clear` | none | read | Answers how a change is taken back instead. |
| `cdkit-cli editor fmt.game_status` | none | read | Whether the game runs (its process id) and the game folder, with the editor closed. |
| `cdkit-cli editor fmt.game_log` | `file`: string, `tail`: integer 1..10000, `errorsOnly`: boolean, `grep`: string, `list`: boolean | read, job | The launcher log's last lines and what the log says about its run, or the list of logs. |
| `cdkit-cli editor exe.rtti_find` | `filter`*: string, `limit`: integer 1..1000 | read, job | RTTI classes of the installed exe by a regular expression: TypeDescriptor rva, every vtable rva. Cached per build. |
| `cdkit-cli editor exe.builds` | none | job | The exe builds kept under app data, which caches they have, and the installed one (archived when first seen). |
| `cdkit-cli editor exe.string_id` | `name`: string, `id`: integer or hex | read, job | Interned string ids: name to the globals its registration writes, or a global's rva to its name. |
| `cdkit-cli editor exe.strings` | `substring`: string, `regex`: string, `encoding`: ascii, utf16, both, `xrefs`: boolean, `file`: string, `max`: integer, `minLen`: integer | read, job | Strings in the exe or another PE by substring or regex, code sections too. |
| `cdkit-cli editor exe.vtable_find` | `slotTargets`: rvas, `minSlots`: integer, `maxSlots`: integer, `rttiOnly`: boolean, `max`: integer | read, job | Vtables by shape, classes without RTTI too; with slotTargets the runs holding a target or a jmp thunk of one. |
| `cdkit-cli editor exe.read` | `rva`*: integer or hex, `len`: integer, `as`: hex, qwords, u32, f32, string, jumptable, `count`: integer | read, job | The file bytes at an rva, typed; qwords and jump tables labelled. |
| `cdkit-cli editor exe.string_xrefs` | `text`: string, `targets`: string[], `utf16`: boolean | read, job | A literal and every RIP lea/mov referencing it, with the function; several texts in one scan. |
| `cdkit-cli editor exe.disasm` | `rva`: integer or hex, `function`: integer or hex, `targets`: rvas, `count`: integer 1..400 | read, job | Intel text with annotations: from an rva, a whole function, or several functions. |
| `cdkit-cli editor exe.callers` | `rva`: integer or hex, `targets`: rvas, `max`: integer, `args`: boolean | read, job | Every reference to an address: branches, through thunks, RIP operands, qwords; with args what each caller passes. |
| `cdkit-cli editor exe.vtable_slots` | `class`: string, `targets`: string[], `from`, `to`: integer, `touches`: offset, `calls`: rva, `vtable`: integer | read, job | A class's vtable functions; touches and calls keep the slots that use a field or reach a function. |
| `cdkit-cli editor exe.insn_grep` | `pattern`: string, `field`: offset, `access`: any, read, write, `callTo`: rva, `range`, `function`, `all`: scope, `context`: integer, `max`: integer | read, job | An instruction over a range, a function or the whole exe. |
| `cdkit-cli editor exe.sigs_check` | `names`: string[], `build`: string, `mods`: string[] | job | The signature registry against a build: hit counts, resolved rva, witness; a failure is named. Stored per build; labels `exe.disasm`. |
| `cdkit-cli editor exe.aob_make` | `rva`*: integer or hex, `minLen`, `maxLen`: integer, `build`: string | read, job | A unique wildcarded pattern for an address; for data also a rip candidate from a code reference. |
| `cdkit-cli editor exe.sigport` | `old`, `new`: string, `names`: string[], `allResolved`, `rematch`: boolean, `tag`: string, `mods`: string[] | job | Pairs two builds' functions and proposes new addresses and rungs for signatures; proposals in a file. |
| `cdkit-cli editor exe.proofs_check` | `build`: string, `write`: boolean, `out`: string, `values`: boolean, `proofsDir`: string | job | The witnesses of `data/dev/proofs` on a build: which per-build tables hold, a failing one named with why; `write` keeps a layout file with those that hold. |
| `cdkit-cli editor exe.schema_derive` | `table`*: string, `cls`: string, `compare`, `prefix`: boolean, `schemaFile`, `headerFile`, `bodyFile`: string | read, job | A table's layout from the exe's row deserializer, proved on the table: exact tiling of every row and a byte-identical re-encode; `compare` beside CDKit's own schema. |
| `cdkit-cli editor crash.report` | `sinceMs`: integer, `context`: boolean, `exeArchive`: string, `sigsFile`: string | read, job | The newest crash dump read: exception, module, function, nearest signature, Windows events, log tails, known messages, a verdict with why (`docs/modding/crash-reports.md`). |
| `cdkit-cli editor log.plugin` | `name`*: string, `list`: boolean, `run`: string, `grep`: string, `tail`: integer 1..100000, `out`: string | read, job | A plugin's log in `bin64`, split into runs, each tagged session or the player's own play. |
| `cdkit-cli editor log.timeline` | `around`, `from`, `to`: string or integer, `seconds`: integer 1..86400, `sources`: array, `grep`, `actor`, `cid`: string, `tail`: integer 1..2000, `files`: array | read, job | Every log of a window on one clock, ordered and filtered; the whole view goes to a file. |
| `cdkit-cli editor log.stamp` | `action`*: start, stop or status | writes app data | The detached stamper: each new `bin64` log line's arrival time, for logs without times. |
| `cdkit-cli editor state.status` | none | read | The active session, the checkpoints, the journal position. |
| `cdkit-cli editor state.checkpoint` | `name`*: string | writes app data | Names the journal's current position. |
| `cdkit-cli editor state.rollback` | `name`*: string | **confirm** | Undoes every journaled change after a checkpoint, byte for byte; refused while the game runs and past a session's start. |
| `cdkit-cli editor state.restore_vanilla` | none | **confirm** | Undoes every journaled change ever; refused while the game runs or a session is active. |
| `cdkit-cli editor store.gc` | `dryRun`: boolean | writes app data, job | Lists, or deletes, the kept file copies no record can ask for. |
| `cdkit-cli editor session.start` | `flightrec`: string, `flightrecRules`: object, `testSave`: string, `saveSafety`: boolean (default true), `park`: array, `parkData`: boolean, `runtime`: object, `devAsi`: boolean, `allowWrite`: boolean, `background`: boolean | **confirm**, job | By default, swaps the player's saves for test copies, journals the swap and checks/controls Steam Cloud. `saveSafety: false` uses live saves, makes no save-content backup or restore, leaves Cloud untouched and skips Cloud/sync and pending-restore checks; Steam may sync or overwrite live saves. Cannot combine with `testSave`. Still refuses with the game running, an update pending or another session marker. |
| `cdkit-cli editor session.end` | none | **confirm**, job | Protected mode restores test saves; saveSafety:false leaves live-save changes in place. `savesUnchanged`, `savesDiff`, `diff`, failures, quarantine, side state and parked mods are reported. |
| `cdkit-cli editor capture.game` | `crop`: object, `max`: integer 16..3840, `quality`: integer 1..100, `png`: boolean, `image`: boolean | writes app data | A picture of the running game's window with nothing injected: JPEG or PNG under the dev folder, the path and image content. |
| `cdkit-cli editor session.game_start` | `timeoutSec`: integer 1..1800 | **confirm**, job | Starts the game through Steam inside a session and waits for its process; arms the crash watch. Refused with no session, a game running or an update pending. Cloud must be off in protected mode; saveSafety:false deliberately leaves it unchanged. |
| `cdkit-cli editor session.game_stop` | none | **confirm**, job | Stops the game this session started; any other is left alone. |
| `cdkit-cli editor session.wait_world` | `timeoutSec`: integer 1..1800, `intervalMs`: integer 100..10000, `titleActions`: array, `titleRetrySec`: integer 2..120, `settleSec`: integer 0..120 | **confirm**, job | Waits for the world by the game's log and a settled picture; can press actions at the title. |
| `cdkit-cli editor ctl.status` | none | read, job | Live control recipes on the installed build: ready or off with why; which per-build tables hold. |
| `cdkit-cli editor ctl.read` | `control`*: string | read, job | A recipe read in the running game: its chain, its fields. |
| `cdkit-cli editor ctl.player_state` | none | read, job | The controlled character: world position, rotation, yaw and facing. |
| `cdkit-cli editor ctl.world_state` | none | read, job | Not running, loading, title screen or in world, with the evidence. |
| `cdkit-cli editor ctl.table_live` | `table`*: string, `keys`: array, `fields`: array, `max`: integer, `compare`: boolean | read, job | A table's rows as the game holds them in memory; against the shipped table on request. |
| `cdkit-cli editor ctl.actors_near` | `radius`: number, `rows`: array, `names`: string, `max`: integer, `includeChildOnly`: boolean, `includeObjects`: boolean | read, job | The actors around the player: name, distance, bearing, relation, rendered, health. |
| `cdkit-cli editor ctl.actors_watch` | `seconds`: integer, `intervalMs`: integer, `radius`: number, `names`: string | read, job | Polls the actors around the player into a result file. |
| `cdkit-cli editor ctl.inventory_state` | `type`: integer, `items`: boolean, `keys`: array, `maxItems`: integer, `countOnly`: boolean, `records`: boolean, `dupes`: boolean, `category`: integer, `group`: integer or string | read, job | The player's inventories: buckets, slots, counts, duplicates. |
| `cdkit-cli editor ctl.teleport` | `place`: string, `x`, `y`, `z`, `yaw`, `toleranceM`: number, `timeoutSec`: integer, `waitIdle`: boolean, `settleMs`, `idleTimeoutSec`: integer, `force`: boolean | **confirm**, job | The game's stage reload to a place or coordinates, with its refusals and the fall guard. |
| `cdkit-cli editor ctl.set_time` | `hour`, `minute`, `day`, `settleMs`: integer, `read`: boolean | **confirm**, job | Sets or reads the time of day; checks the write stuck. |
| `cdkit-cli editor ctl.places_list` | `kind`, `filter`: string | read | The named test spots: usable, deadly, wanted. |
| `cdkit-cli editor ctl.places_import` | none | job | Places from the game's tables into app data, for this build. |
| `cdkit-cli editor ctl.places_find` | `text`, `kind`: string, `near`: string or object, `radius`: number, `max`: integer, `spoilerSafe`: boolean | read | Searches the imported places. |
| `cdkit-cli editor ctl.world_survey` | `place`, `kind`: string, `near`: string or object, `n`: integer, `radius`: number, `shotMax`: integer | **confirm**, job | Goes to places and records what is there. |
| `cdkit-cli editor ctl.game_save` | `slot`, `downs`, `skipSaveable`, `holdMs`, `timeoutMs`, `settleMs`: integer, `allowSlot100`, `close`: boolean | **confirm**, job | Saves through the game's menus, in a session only; protected mode uses isolated saves, while saveSafety:false writes the player's live saves. |
| `cdkit-cli editor ctl.game_load` | `slot`, `row`, `holdMs`, `timeoutSec`, `settleMs`: integer, `close`: boolean | **confirm**, job | Loads through the game's menus, in a session only; protected mode uses isolated saves, while saveSafety:false loads the player's live saves. |
| `cdkit-cli editor ctl.kit_status` | none | **confirm**, job | The control plugin in the running game: each unit on or off with its reason. |
| `cdkit-cli editor ctl.set_weather` | `rain`, `snow`, `windSpeed`, `windBlend`, `off` | **confirm**, job | Overrides the weather through the control plugin. The data side is `weather.*`. |
| `cdkit-cli editor ctl.free_camera` | `on`, `x`, `y`, `z`, `yaw`, `pitch` | **confirm**, job | Places the renderer camera through the control plugin. |
| `cdkit-cli editor ctl.spawn_npc` | `characterKey`, `x`, `y`, `z`, `spawnType`, `timeoutMs`, `verify`, `verifyMs`, `verifyRadiusM` | **confirm**, job | Spawns a character through the engine's own request; they do not fight. |
| `cdkit-cli editor ctl.spawn_item` | `itemKey`, `count`, `timeoutMs` | **confirm**, job | Gives an item, skipping the cheat request's permission gate on purpose; by default effects use isolated save copies, while saveSafety:false can persist changes to live saves. |
| `cdkit-cli editor ctl.drop_items` | `key`, `count`, `n`, `spread`, `around`, `timeoutMs` | **confirm**, job | Stages loot on the ground around the player. |
| `cdkit-cli editor ctl.godmode` | `on`, `timeoutMs` | **confirm**, job | No HP damage for the player in a session; everyone else untouched. |
| `cdkit-cli editor trace.system` | `systems`, `roots`, `depth`, `mode`, `stack`, `arm`, `tag`, `activate`, `load`, `ttd` | **confirm**, job | A checked hook list for the devtrace plugin; refuses packed code. |
| `cdkit-cli editor trace.view` | `tag`, `jsonl` | job | A recording as a nested, named call view and Perfetto JSON. |
| `cdkit-cli editor ttd.record` | `action`, `mode`, `timeoutSec`, `ringMb`, `waitSeconds` | **confirm**, job | Attaches Microsoft's time-travel recorder, elevated, to the game of a session. It records a protected process; external, and named when absent. |
| `cdkit-cli editor ttd.walk` | `trace`, `focus`, `depth`, `island`, `hide`, `names`, `functions` | job | A trace as named call trees, per island. |
| `cdkit-cli editor re.search` | `query`, `kinds`, `limit`, `offset` | job | What is known about the program, ranked, each hit with its source. |
| `cdkit-cli editor re.lookup` | `rva`, `name`, `detailed` | job | One card of everything known about a function. |
| `cdkit-cli editor scenario.list` | none | unspecified | The scenarios found; a file that does not read, with its error. |
| `cdkit-cli editor scenario.run` | `file`, `vars`, `session` (`saveSafety`: boolean, default true) | **confirm**, job | One scenario with its session and teardown; pass or fail per step, the report's path. `session.saveSafety: false` uses live saves and skips save/Cloud protections for a deliberate research run. |
| `cdkit-cli editor regression.run` | `filter`, `vars`, `session` (`saveSafety`: boolean, default true) | **confirm**, job | Every scenario in one session. `session.saveSafety: false` uses live saves and skips save/Cloud protections for a deliberate research run. |
| `cdkit-cli editor scenario.baseline_update` | `scenario`, `name` | unspecified | The newest capture of a step as its baseline. |
| `cdkit-cli editor image.probe` | `file`, `crop` | unspecified | Average colour of a region. |
| `cdkit-cli editor image.diff` | `a`, `b`, `crop`, `threshold` | unspecified | Differing pixels between two pictures. |
| `cdkit-cli editor image.mockup_compare` | `mockup`, `gamePng`, `tab`, `regions`, `width`, `height`, `threshold` | job | An HTML mockup next to a game screenshot: pairs, sheet, a ratio per region. |
| `cdkit-cli editor flightrec.status` | none | unspecified | Is the flight recorder installed; its kept copies. |
| `cdkit-cli editor flightrec.install` | `tag` | **confirm** | Installs the flight recorder, only on a person's own choice. |
| `cdkit-cli editor flightrec.uninstall` | `purge` | **confirm** | Takes it out. |
| `cdkit-cli editor drive.pad` | `buttons`: array, `lx`, `ly`, `rx`, `ry`, `lt`, `rt`: number, `holdMs`, `gapMs`: integer, `sequence`: array, `user`, `connectMs`: integer, `off`: boolean | **confirm**, job | Gamepad presses through a virtual XInput controller; fails if the game did not read them. |
| `cdkit-cli editor ctl.ui_root_state` | `name`*: string, `max`: integer | read, job | Is a screen shown: its root class's instances, displayed by the flag rule. |
| `cdkit-cli editor ctl.ui_focus` | `root`: string, `displayedOnly`: boolean, `max`: integer | read, job | The item lists and their focus, the focused one first. |
| `cdkit-cli editor ctl.ui_element` | `id`*: string, `root`: string, `depth`: integer, `maxNodes`: integer | read, job | An element by markup id: flags, displayed, text, component, children. |
| `cdkit-cli editor ctl.open_panel` | `panel`*: string, `waitMs`: integer | **confirm**, job | The game's own menu call for a view name, behind the session's switch; checks a panel opened. |
| `cdkit-cli editor ctl.screen_list` | none | read | The screen recipes. |
| `cdkit-cli editor ctl.open_screen` | `name`*: string, `closeFirst`: boolean | **confirm**, job | A screen by recipe: steps, check, retry. Never moves the player. |
| `cdkit-cli editor dev.mod_reload` | `package`: string, `timeoutSec`: integer | **confirm**, job | Stop, replace the session's package, start, wait for the world. |
| `cdkit-cli editor dev.ui_iterate` | `package`: string, `screen`: string, `timeoutSec`: integer | **confirm**, job | Reload, open a screen, a PNG. |
| `cdkit-cli editor drive.keys` | `keys`*: string, `holdMs`: integer 0..10000, `modGapMs`: integer 0..1000, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `expectLog`: object | **confirm**, job | Keys into the game this session started, by physical position; scan-code SendInput from outside its process. |
| `cdkit-cli editor drive.click` | `x`*: integer, `y`*: integer, `button`: string, `expectLog`: object | **confirm**, job | A click at client-area pixels; side buttons too. |
| `cdkit-cli editor drive.wheel` | `notches`*: integer -20..20, `x`: integer, `y`: integer, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `expectLog`: object | **confirm**, job | The mouse wheel. |
| `cdkit-cli editor drive.action` | `action`*: string, `binding`: string, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `modGapMs`: integer 0..1000, `expectLog`: object | **confirm**, job | The key the game binds to a named action. |
| `cdkit-cli editor drive.mode` | `background`: boolean | unspecified | Background input of a session: its state, or the switch to real input and back. |
| `cdkit-cli editor drive.actions_list` | `filter`: string | read, job | The game's input actions, their bindings and what drive.action would send; offline. |
| `cdkit-cli editor port.update` | `mods`, `dry`, `install`, `commit` | **confirm**, job | Plan only by default; set `dry: false` to run the update. A real update requires confirmation. |
| `cdkit-cli editor port.snapshot` | `label`: string, `includeMods`, `deep`: boolean, `lang`: string, `tablePack`, `exe`: boolean | job | Digests of this build (files, tables per row, UI, strings, RTTI, signatures) and its table pack, in the app data folder. |
| `cdkit-cli editor port.snapshot_diff` | `from`*, `to`*: string | read, job | Two snapshots compared, or the game-update baseline against one. |
| `cdkit-cli editor port.impact` | `mods` | job | What the installed build means for each mod. |
| `cdkit-cli editor port.pair` | `old`, `new`, `work`, `values` | job | Values carried by two ways, with a byte check. |
| `cdkit-cli editor release.package` | `name`, `dir`, `version`, `project`, `plugins`, `sideFiles`, `out`, `overwrite`, `zip` | job | A mod's release package with hashes. |
| `cdkit-cli editor release.install` | `name`, `package`, `backup`, `settleSec`, `group` | **confirm**, job | Into the game folder: backup, mods deploy, plugin files, hashes; waits for a running game. |
| `cdkit-cli editor release.install_status` | `name` | unspecified | The newest install, and whether its files still match. |
| `cdkit-cli editor release.uninstall` | `name` | **confirm**, job | Takes it out again; the diff against before. |
| `cdkit-cli editor release.cold_start` | `runs`: integer 1..5, `timeoutSec`: integer 20..600, `ready`: object, `plugins`: array | **confirm**, job | A cold start of what is installed through Steam, no session: each plugin's ready line, stopped at the title, no save loaded. |
| `cdkit-cli editor session.cloud_restore` | none | **confirm**, job | Tries again to switch Steam Cloud back on after a session that could not; only with the saves as they were. |
| `cdkit-cli editor session.update_guard` | none | read | Steam's pending update and auto-update setting, CDKit's update block, a pending Cloud restore. |
| `cdkit-cli editor session.testsave_capture` | `name`*: string | writes app data | Copies only isolated session saves to a named test save set; unavailable with saveSafety:false. |
| `cdkit-cli editor session.testsave_list` | none | read | The named test save sets. |
| `cdkit-cli editor probe.status` | none | read | The in-game dev layer of a session started with devAsi: true (docs/DEV_ASI.md). Its version, the game's build stamp and size, module base, uptime, the game-thread hook's state and how the frame function was found, the queue depth. |
| `cdkit-cli editor probe.rtti_vtable` | `name`*: string | read | Resolves an RTTI class in the running game to its vtable address and RVA. name: without namespace (pa:: then global is tried), a::b, or mangled. |
| `cdkit-cli editor probe.objects_find` | `name`*: string, `max`: integer 1..4096, `budgetMs`: integer 1..30000 | read | Live instances of an RTTI class: a scan of private read-write memory for its vtable pointer. complete: false: the budget ran out or more than max exist. |
| `cdkit-cli editor probe.object_typeof` | `addr`*: string | read | The RTTI class of the object at addr: its vtable pointer, then COL and TypeDescriptor. 404 when *addr is no vtable. |
| `cdkit-cli editor probe.object_read` | `addr`*: string, `follow`: array, `layout`*: {name, off, type}[], `typeof`: boolean | read | Typed fields of a game object. follow: offsets of a pointer chain applied first. layout: {name, off, type}[], type u8 i8 u16 i16 u32 i32 u64 i64 f32 f64 ptr bool str wstr bytes:N. typeof adds the class. |
| `cdkit-cli editor probe.object_explore` | `addr`*: string, `depth`: integer 0..6, `size`: integer 16..4096, `maxNodes`: integer 1..2000, `find`: number or string, `findAs`: enum | read | A read-only pointer walk from addr, breadth first up to depth: every qword classified (vtable, RTTI object, pointer into the exe, heap, vector, text, numbers); a pointer seen before ends there. find: a value (a whole number, a fraction, 0x.. or a text): every path where it stands. The full dump goes to a file named in the answer. |
| `cdkit-cli editor probe.mem_read` | `addr`*: string, `len`: integer 1..4096 | read | Up to 4096 bytes of game memory, each page checked and the read guarded; hex. An unreadable range is an error, no fault. |
| `cdkit-cli editor probe.aob_scan` | `pattern`*: string, `max`: integer 1..256, `where`: enum, `budgetMs`: integer 1..30000 | read | A byte pattern over the live game: ?? and nibble wildcards, gaps [a-b], a \| marker. where: image (default) or heap. budgetMs bounds it; complete says whether it covered all. |
| `cdkit-cli editor probe.ping` | none | read | Runs an empty job on the game thread: its thread id and frame count, the proof that the frame hook runs. 503 no hook, 504 no frame took it within 2 s. |
| `cdkit-cli editor probe.perf` | `frames`: integer 1..4096 | read | Frame times over the last frames, measured at the frame hook: avg, p50, p95, p99, max, fps. |
| `cdkit-cli editor probe.log` | `tail`: integer 1..1000, `grep`: string, `module`: string | read | The dev layer's log, newest last. tail: lines (default 100). grep: an expression, module: a text the line holds; both search the last 1000. |
| `cdkit-cli editor probe.mem_write` | `addr`*: string, `hex`*: string | **confirm** | Writes bytes to game memory on the game thread, data only: an executable page is refused. The answer holds the previous bytes, so another write undoes it; gone with the process. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli editor probe.mem_alloc` | `size`*: integer 1..1048576 | **confirm** | Zeroed read-write memory owned by the dev layer, at most 64 live blocks: room for strings a call needs. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli editor probe.mem_free` | `addr`*: string | **confirm** | Frees a block of probe.mem_alloc. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli editor probe.call` | `rva`: string, `addr`: string, `args`: array, `floatArgs`: array, `allowNoPdata`: boolean, `timeoutMs`: integer 1..10000 | **confirm** | Calls a game function on the game thread under a fault guard: rva or addr, exactly one, a function start inside the game image (a 5-byte jmp thunk is followed one level; allowNoPdata accepts a leaf after padding; a mid-function address is refused). args: up to 12 hex values. floatArgs: f32s for positions 1-4, null where none. rax comes back; a fault answers 500 and the game runs on. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `cdkit-cli editor probe.dll_load` | `path`*: string, `name`: string | **confirm** | Hot-loads a dev plugin DLL into the running game: a copy under the shadow folder (the build's own file stays free), LoadLibrary, its init on the game thread (docs/DEV_ASI.md "Plugin ABI"). Behind the session's switch (allowWrite). |
| `cdkit-cli editor probe.dll_unload` | `name`*: string | **confirm** | Unloads a hot-loaded plugin: its shutdown on the game thread, then FreeLibrary. A fault or a missing frame keeps it loaded and says so. |
| `cdkit-cli editor probe.dll_list` | none | read | The plugins the dev layer has loaded: name, path, base, when. |
| `cdkit-cli editor probe.plugin_reload` | `name`*: string, `test`: boolean, `settleMs`: integer 0..60000, `readyPattern`: string, `timeoutSec`: integer 10..900 | **confirm**, job | One call per native change in a running session, no game restart: dev.native_build, then a tracer and the plugin's previous copy out, the new DLL in, its log lines since (settleMs, or until readyPattern). A failed build answers with file:line and the game keeps the old copy. A mod's installed .asi keeps running unless the session parked it. Behind the session's switch (allowWrite). |
| `cdkit-cli editor dev.native_build` | `name`*: string, `test`: boolean, `timeoutSec`: integer 10..900 | read, job | Builds a plugin: cmake --build <a mod root>\<name>\native\build, errors as file, line, code, text; its *_tests.exe run unless test: false. Mod roots: CDKIT_DEV_MOD_ROOTS. native/build must be configured. |
