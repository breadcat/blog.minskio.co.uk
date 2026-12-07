
---
title: "Vidyaplace skill calculator"
date: 2026-12-04T14:52:00
tags: [ "Games", "Snippets", "Tools"]
---

If you've been looking over my git repos at all over the past year, you've probably seen a few vscape related scripts and things.

I use the skill calculator available on [the Wiki](https://vscape.wikidot.com/) however it doesn't support partial level progress, which as you approach your final few hundred thousand XP makes it pretty useless. Here's my little edit of the existing calculator code to support raw XP input, thus solving the problem:
<style>
  label { display: block; margin-bottom: 6px; font-weight: 600; }
  input, select, button { box-sizing: border-box; font: inherit; }
  input, select { width: 100%; padding: 8px 10px; border: 1px solid #aaa; border-radius: 4px; background: white; }
  button { padding: 9px 22px; border: 1px solid #555; border-radius: 4px; background: #e7e7e7; cursor: pointer; }
  button:hover { background: #d8d8d8; }
  #current-level { margin: -4px 0 14px; color: #444; font-size: .95rem; }
  .options { margin: 12px 0 4px; text-align: left; }
  .options label { display: inline-flex; align-items: center; gap: 7px; margin: 5px 12px 5px 0; font-weight: 400; }
  .options input { width: auto; }
  #exp-diff { margin: 22px 0 10px; text-align: center; font-weight: 600; }
  #skill-note { margin: 10px 0; color: #555; font-size: .9rem; }
  #generated-table { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; background: white; font-size: .92rem; }
  th, td { border: 1px solid #555 !important; padding: 5px 8px; text-align: center; }
  tr#header { background: #c9c9c9; font-weight: 600; }
  @media (max-width: 600px) { body { padding: 12px 8px 30px; } .controls { padding: 16px; } table { font-size: .8rem; } th, td { padding: 5px 4px; } }
</style>


  <section class="controls">
    <div class="field">
      <label for="skill">Skill</label>
      <select id="skill">
        <option>Agility</option><option>Combat</option><option>Construction</option><option>Cooking</option><option>Crafting</option><option>Farming</option><option>Firemaking</option><option>Fishing</option><option>Fletching</option><option>Herblore</option><option>Hunter</option><option>Magic</option><option>Mining</option><option>Prayer</option><option>Runecrafting</option><option>Slayer</option><option>Smithing</option><option>Thieving</option><option>Woodcutting</option>
      </select>
    </div>
    <div class="field">
      <label for="start-xp">Current XP</label>
      <input id="start-xp" type="text" inputmode="numeric" pattern="[0-9,]*" autocomplete="off" value="0" oninput="updateCurrentLevel()" onblur="validateLevel()">
    </div>
    <div id="current-level">Current level: 1</div>
    <div class="field">
      <label for="goal-level">Goal Level</label>
      <input id="goal-level" type="number" min="2" max="99" step="1" value="2">
    </div>
    <div class="options">
      <label id="ectofuntus-text"><input id="ectofuntus" type="checkbox"> Ectofuntus</label>
      <label id="gilded-altar-text"><input id="gilded-altar" type="checkbox"> Gilded Altar</label>
      <label id="mage-training-arena-text"><input id="mage-training-arena" type="checkbox"> Mage Training Arena</label>
    </div>
    <button type="button" onclick="calculateActions()">Calculate</button>
  </section>
  <div id="exp-diff" aria-live="polite"></div>
  <p id="skill-note"></p>
  <div id="generated-table"></div>

<script type="text/javascript">
    var exp_mod = 2.25;
    var exp_arr = generateExperienceArray();

    document.getElementById("start-xp").value = 0;
    document.getElementById("goal-level").value = 2;
    document.getElementById("ectofuntus").style.display = "none";
    document.getElementById("gilded-altar").style.display = "none";
    document.getElementById("ectofuntus-text").style.display = "none";
    document.getElementById("gilded-altar-text").style.display = "none";
    document.getElementById("mage-training-arena").style.display = "none";
    document.getElementById("mage-training-arena-text").style.display = "none";

    function levelFromExperience(xp) {
        var level = 1;
        for (var i = 2; i <= 99; i++) {
            if (xp >= exp_arr[i]) level = i;
            else break;
        }
        return level;
    }

    function updateCurrentLevel() {
        var field = document.getElementById("start-xp");
        // HTML number inputs reject commas, so use a text input and strip
        // thousands separators as the user types or pastes an XP value.
        field.value = field.value.replace(/,/g, "");
        var xp = Number(field.value);
        if (!Number.isFinite(xp) || field.value.trim() === "") {
            document.getElementById("current-level").textContent = "Enter your current XP";
            return;
        }
        xp = Math.max(0, Math.min(Math.floor(xp), exp_arr[99]));
        document.getElementById("current-level").textContent = "Current level: " + levelFromExperience(xp);
    }

    function validateLevel() {
        var xpField = document.getElementById("start-xp");
        xpField.value = xpField.value.replace(/,/g, "");
        var xp = Number(xpField.value);
        if (!Number.isFinite(xp) || xpField.value === "") xp = 0;
        xp = Math.max(0, Math.min(Math.floor(xp), exp_arr[99]));
        xpField.value = xp;
        var curLevel = levelFromExperience(xp);
        var goalField = document.getElementById("goal-level");
        var goalLevel = parseInt(goalField.value, 10);
        if (!Number.isInteger(goalLevel) || goalLevel < 2) goalLevel = Math.min(curLevel + 1, 99);
        if (curLevel < 99 && goalLevel <= curLevel) goalLevel = curLevel + 1;
        goalField.value = Math.min(99, goalLevel);
        updateCurrentLevel();
    }

    function isValidInteger(number) {
        return Number.isInteger(Number(number)) && Number(number) >= 1 && Number(number) <= 99;
    }

    // Called when the user presses the 'Calculate' button
    function calculateActions() {
        var skill = document.getElementById("skill").value;
        var skill_arr = getSkillArray(skill);

        // Get the experience values we'll be working with
        validateLevel();
        var curXp = parseInt(document.getElementById("start-xp").value, 10);
        var curLevel = levelFromExperience(curXp);
        var goalLevel = parseInt(document.getElementById("goal-level").value, 10);
        var curExp = curXp;
        var goalExp = exp_arr[goalLevel];
        var diffExp = Math.max(0, goalExp - curExp);

        document.getElementById("exp-diff").innerHTML = "You need " + prettyNumber(diffExp) + " experience.";

        // Create table
        var paragraph = document.getElementById("generated-table")

        // Remove old tables
        var tables = document.getElementsByTagName('table');
        while (tables.length > 0)
            tables[0].parentNode.removeChild(tables[0]);

        // Build new table
        var tbl = document.createElement('table');
        tbl.style.width = '75%';
        tbl.setAttribute('border', '1');

        // Booleans to shape table, set per skill
        var usesMaterials = false;
        var usesLoot = false;
        var isCombat = false;
        var usesType = false;
        var isSlayer = false;

        document.getElementById("ectofuntus").style.display="none";
        document.getElementById("gilded-altar").style.display="none";
        document.getElementById("ectofuntus-text").style.display="none";
        document.getElementById("gilded-altar-text").style.display="none";
        document.getElementById("mage-training-arena").style.display="none";
        document.getElementById("mage-training-arena-text").style.display="none";

        document.getElementById("skill-note").textContent = "";

        // Set head
        switch (skill) {
            case "Agility":
                header = ["Course", "Laps", "Required Level"];
                break;
            case "Combat":
                header = ["Monster", "Kills", "Combat Level"];
                isCombat = true;
                break;
            case "Construction":
                header = ["Furniture", "Number to craft", "Materials", "Material Cost", "Required Level"];
                document.getElementById("skill-note").textContent = "Material Cost is the cost of milling or purchasing the materials from the Sawmill in Varrock.";
                break;
            case "Cooking":
                header = ["Food", "Number to cook", "Required Level"];
                break;
            case "Crafting":
                header = ["Item", "Number to craft", "Materials", "Required Level"];
                usesMaterials = true;
                break;
            case "Farming":
                header = ["Produce", "Number of plants", "Type", "Required Level"];
                usesType = true;
                break;
            case "Firemaking":
                header = ["Log", "Number to burn", "Materials", "Required Level"];
                usesMaterials = true;
                break;
            case "Fishing":
                header = ["Fish", "Number to fish", "Required Level"];
                break;
            case "Fletching":
                header = ["Item", "Number to fletch", "Materials", "Required Level"];
                usesMaterials = true;
                break;
            case "Herblore":
                header = ["Item", "Number to craft", "Materials", "Required Level"];
                usesMaterials = true;
                break;
            case "Hunter":
               header = ["Creature", "Number to catch", "Capture Method", "Required Level"]
               usesType = true;
               break;
            case "Magic":
                header = ["Spell", "Number to cast", "Type", "Runes", "Rune Cost", "Required Level"];
                document.getElementById("mage-training-arena").style.display="inline";
                document.getElementById("mage-training-arena-text").style.display="inline";
                document.getElementById("skill-note").textContent = "Combat spells factor in damage experience assuming you hit 50% of the max hit with each cast. The rune costs are based on the cost of purchasing the runes from the NPC-run stores.";
                break;
            case "Mining":
                header = ["Ore", "Number to mine", "Required Level"];
                break;
            case "Prayer":
                header = ["Item", "Number to bury" ];
                document.getElementById("ectofuntus").style.display="inline";
                document.getElementById("gilded-altar").style.display="inline";
                document.getElementById("ectofuntus-text").style.display="inline";
                document.getElementById("gilded-altar-text").style.display="inline";
                break;
            case "Runecrafting":
                header = ["Rune", "Number to craft", "Required Level"];
                break;
            case "Slayer":
                header = ["Monster", "Kills", "Required Level", "Combat Level"];
                isSlayer = true;
                break;
            case "Smithing":
                header = ["Item", "Number to smith", "Materials", "Required Level"];
                usesMaterials = true;
                break;
            case "Thieving":
                header = ["Object", "Number to thieve", "Required Level"];
                break;
            case "Woodcutting":
                header = ["Tree", "Number to cut", "Required Level"];
                break;
            default:
                header = ["Activity", "Number of actions", "Required Level"];
                document.getElementById("skill-note").textContent = "";
                break;
        }

        for (var row = 0; row < skill_arr.length + 1; row++) {
            var tr = tbl.insertRow();
            for (var cell = 0; cell < header.length; cell++) {
                var text = "Cell";
                var td = tr.insertCell();

                if (row == 0) {
                    text = header[cell];
                    tr.id = "header";
                    td.width = "auto";
                }
                else if (row >= 1) {
                    tr.id = "value";
                    td.width = "auto";
                    if (cell == 0) {
                        text = skill_arr[row - 1].name;
                    }
                    if (cell == 1) {
                        var exp = skill_arr[row - 1].exp;

                        if ( skill == "Prayer" ) {
                            if ( document.getElementById("ectofuntus").checked == true ) {
                                exp *= 4;
                            }
                            else if ( document.getElementById("gilded-altar").checked == true ) {
                                exp *= 3.5;
                            }
                        }

                        if ( skill == "Magic" ) {
                            if ( document.getElementById("mage-training-arena").checked == true ) {
                                exp *= 0.75;
                            }
                            if ( skill_arr[row - 1].type == "Combat" ) {
                                exp += (Math.ceil(skill_arr[row - 1].max_hit/2))
                            }
                        }

                        var action_count = Math.ceil(diffExp / (exp * exp_mod));
                        text = prettyNumber(action_count);
                    }

                    if ( skill == "Construction" ) {
                        // Materials
                        if (cell == 2) {
                            text = "";
                            mat_arr = skill_arr[row - 1].materials;
                            // Skip this if mats aren't set
                            if (typeof mat_arr != "undefined") {
                                for (var mat = 0; mat < mat_arr.length; mat++) {
                                    console.log(mat_arr[mat].name)
                                    name = mat_arr[mat].name;
                                    count = mat_arr[mat].count
                                    count = count * action_count;
                                    mat_str = prettyNumber(count) + " " + name + "";
                                    if (mat != mat_arr.length - 1) {
                                        mat_str = mat_str + ", ";
                                    }
                                    text = text + mat_str;
                                }
                            }
                        }
                        // Material cost
                        if (cell == 3) {
                            text = "";
                            mat_cost = skill_arr[row - 1].material_cost;
                            // Skip this if mat cost isn't set
                            if (typeof mat_cost != "undefined") {
                                text = prettyNumber(mat_cost * action_count) + " gp";
                            }
                        }
                        // Required Level
                        if (cell == 4) {
                            text = prettyNumber(skill_arr[row - 1].unlocked);
                        }
                    }
                    else if ( skill == "Magic" ) {
                        // Type
                        if (cell == 2) {
                            text = skill_arr[row - 1].type;
                        }
                        // Runes
                        if (cell == 3) {
                            text = "";
                            mat_arr = skill_arr[row - 1].materials;
                            // Skip this if mats aren't set
                            if (typeof mat_arr != "undefined") {
                                for (var mat = 0; mat < mat_arr.length; mat++) {
                                    console.log(mat_arr[mat].name)
                                    name = mat_arr[mat].name;
                                    count = mat_arr[mat].count
                                    count = count * action_count;
                                    mat_str = prettyNumber(count) + " " + name + "";
                                    if (mat != mat_arr.length - 1) {
                                        mat_str = mat_str + ", ";
                                    }
                                    text = text + mat_str;
                                }
                            }
                        }
                        // Rune Cost
                        if (cell == 4) {
                            text = "";
                            cost = 0;
                            mat_arr = skill_arr[row - 1].materials;
                            // Skip this if mats aren't set
                            if (typeof mat_arr != "undefined") {
                                for (var mat = 0; mat < mat_arr.length; mat++) {
                                    console.log(mat_arr[mat].name)
                                    name = mat_arr[mat].name;
                                    count = mat_arr[mat].count

                                    switch (name) {
                                        case "Air rune":
                                            rune_cost = 4;
                                            break;
                                        case "Water rune":
                                            rune_cost = 4;
                                            break;
                                        case "Earth rune":
                                            rune_cost = 4;
                                            break;
                                        case "Fire rune":
                                            rune_cost = 4;
                                            break;
                                        case "Mind rune":
                                            rune_cost = 3;
                                            break;
                                        case "Body rune":
                                            rune_cost = 3;
                                            break;
                                        case "Chaos rune":
                                            rune_cost = 90;
                                            break;
                                        case "Death rune":
                                            rune_cost = 180;
                                            break;
                                        case "Blood rune":
                                            rune_cost = 400;
                                            break;
                                        case "Soul rune":
                                            rune_cost = 300;
                                            break;
                                        case "Law rune":
                                            rune_cost = 240;
                                            break;
                                        case "Nature rune":
                                            rune_cost = 180;
                                            break;
                                        case "Cosmic rune":
                                            rune_cost = 50;
                                            break;
                                        default:
                                            rune_cost = 0;
                                            break;
                                    }
                                    cost += ( count * rune_cost ) * action_count;
                                }
                                text = prettyNumber(cost) + " gp";
                            }
                        }
                        // Required Level
                        if (cell == 5) {
                            text = prettyNumber(skill_arr[row - 1].unlocked);
                        }
                    }
                    else if (isCombat) {
                        if (cell == 2) {
                            text = prettyNumber(skill_arr[row - 1].level);
                        }
                        if (usesLoot) {
                            if (cell == 3) {
                                text = skill_arr[row - 1].loot;
                            }
                        }
                    }
                    else if (isSlayer) {
                        if (cell == 3) {
                            text = prettyNumber(skill_arr[row - 1].level);
                        }

                        if (cell == 2) {
                            text = skill_arr[row - 1].unlocked;
                        }
                    }
                    else if (usesMaterials) {
                        if (cell == 2) {
                            text = "";
                            mat_arr = skill_arr[row - 1].materials;
                            // Skip this if mats aren't set
                            if (typeof mat_arr != "undefined") {
                                for (var mat = 0; mat < mat_arr.length; mat++) {
                                    console.log(mat_arr[mat].name)
                                    name = mat_arr[mat].name;
                                    count = mat_arr[mat].count
                                    count = count * action_count;
                                    mat_str = prettyNumber(count) + " " + name + "";
                                    if (mat != mat_arr.length - 1) {
                                        mat_str = mat_str + ", ";
                                    }
                                    text = text + mat_str;
                                }
                            }
                        }
                        if (cell == 3) {
                            text = prettyNumber(skill_arr[row - 1].unlocked);
                        }
                    }
                    else if (usesType) {
                        if (cell == 2) {
                            text = skill_arr[row - 1].type;
                        }
                        if (cell == 3) {
                            text = prettyNumber(skill_arr[row - 1].unlocked);
                        }
                    }
                    else if (usesLoot) {
                        if (cell == 2) {
                            text = skill_arr[row - 1].loot;
                        }
                        if (cell == 3) {
                            text = prettyNumber(skill_arr[row - 1].unlocked);
                        }
                    }
                    else {
                        if (cell == 2) {
                            text = prettyNumber(skill_arr[row - 1].unlocked);
                        }
                    }
                }

                td.appendChild(document.createTextNode(text));
                td.style.border = '1px solid black';
            }
        }
        paragraph.appendChild(tbl)
    }

    function prettyNumber(number) {
        return number.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
    }

    function getSkillArray(skill) {
        switch (skill) {
            case "Agility":
                return generateAgilityArray();
                break;
            case "Combat":
                return generateCombatArray();
                break;
            case "Construction":
                return generateConstructionArray();
                break;
            case "Cooking":
                return generateCookingArray();
                break;
            case "Crafting":
                return generateCraftingArray();
                break;
            case "Farming":
                return generateFarmingArray();
                break;
            case "Firemaking":
                return generateFiremakingArray();
                break;
            case "Fishing":
                return generateFishingArray();
                break;
            case "Fletching":
                return generateFletchingArray();
                break;
            case "Herblore":
                return generateHerbloreArray();
                break;
            case "Hunter":
                return generateHunterArray();
                break;
            case "Magic":
                return generateMagicArray();
                break;
            case "Mining":
                return generateMiningArray();
                break;
            case "Prayer":
                return generatePrayerArray();
                break;
            case "Runecrafting":
                return generateRunecraftingArray();
                break;
            case "Slayer":
                return generateSlayerArray();
                break;
            case "Smithing":
                return generateSmithingArray();
                break;
            case "Thieving":
                return generateThievingArray();
                break;
            case "Woodcutting":
                return generateWoodcuttingArray();
                break;
        }
    }

    function generateExperienceArray() {
        var t_arr = [];
        var points = 0;
        var output = 0;
        t_arr.push(0);
        t_arr.push(0);
        for (lvl = 1; lvl <= 99; lvl++) {
            points += Math.floor(lvl + 300.0 * Math.pow(2.0, lvl / 7.0));
            output = Math.floor(points / 4);
            output = Math.round(output);
            t_arr.push(output);
        }
        return t_arr;
    }

    // Scenes of horror
    // Should probably use a csv for this
    function generateAgilityArray() {
        var t_arr = [];
        t_arr.push({
            name: "Gnome Stronghold Course",
            unlocked: 1,
            exp: 86.5
        });
        t_arr.push({
            name: "Agility Pyramid",
            unlocked: 30,
            exp: 1022
        });
        t_arr.push({
            name: "Barbarian Outpost Course",
            unlocked: 35,
            exp: 153.3
        });
        t_arr.push({
            name: "Ape Atoll Course",
            unlocked: 48,
            exp: 580
        });
        t_arr.push({
            name: "Wilderness Course",
            unlocked: 52,
            exp: 571.4
        });
        t_arr.push({
            name: "Werewolf Agility Course",
            unlocked: 60,
            exp: 540
        });
        t_arr.push({
            name: "Dorgesh-Kaan Course",
            unlocked: 70,
            exp: 2750
        });
        return t_arr;
    }

    function generateCombatArray() {
        var t_arr = [];
        t_arr.push({
            name: "Chicken",
            level: 1,
            exp: 12
        });
        t_arr.push({
            name: "Gnome troop",
            level: 1,
            exp: 8
        });
        t_arr.push({
            name: "Cow",
            level: 2,
            exp: 32,
            loot: "Cowhide, Raw beef, Bones"
        });
        t_arr.push({
            name: "Goblin",
            level: 2,
            exp: 20
        });
        t_arr.push({
            name: "Man/Woman",
            level: 2,
            exp: 28,
            loot: ""
        });
        t_arr.push({
            name: "Seagull",
            level: 2,
            exp: 24,
            loot: ""
        });
        t_arr.push({
            name: "Giant spider",
            level: 2,
            exp: 20,
            loot: ""
        });
        t_arr.push({
            name: "Seagull",
            level: 3,
            exp: 40,
            loot: ""
        });
        t_arr.push({
            name: "Monk",
            level: 5,
            exp: 64,
            loot: ""
        });
        t_arr.push({
            name: "Dark wizard",
            level: 7,
            exp: 48,
            loot: ""
        });
        t_arr.push({
            name: "Barbarian",
            level: 9,
            exp: 14,
            loot: ""
        });
        t_arr.push({
            name: "Al-Kharid warrior",
            level: 9,
            exp: 74,
            loot: ""
        });
        t_arr.push({
            name: "Thug",
            level: 10,
            exp: 72,
            loot: ""
        });
        t_arr.push({
            name: "Barbarian",
            level: 10,
            exp: 18,
            loot: ""
        });
        t_arr.push({
            name: "Minotaur",
            level: 12,
            exp: 40,
            loot: ""
        });
        t_arr.push({
            name: "Goblin",
            level: 13,
            exp: 60,
            loot: ""
        });
        t_arr.push({
            name: "Rock Crab",
            level: 13,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Elemental wizard",
            level: 13,
            exp: 100,
            loot: ""
        });
        t_arr.push({
            name: "Iban disciple",
            level: 13,
            exp: 80,
            loot: ""
        });
        t_arr.push({
            name: "Icefiend",
            level: 13,
            exp: 60,
            loot: ""
        });
        t_arr.push({
            name: "Chaos druid",
            level: 13,
            exp: 80,
            loot: ""
        });
        t_arr.push({
            name: "Scorpion",
            level: 14,
            exp: 68,
            loot: ""
        });
        t_arr.push({
            name: "Unicorn",
            level: 15,
            exp: 76,
            loot: ""
        });
        t_arr.push({
            name: "Barbarian",
            level: 17,
            exp: 96,
            loot: ""
        });
        t_arr.push({
            name: "Khazard trooper",
            level: 19,
            exp: 88,
            loot: ""
        });
        t_arr.push({
            name: "Black bear",
            level: 19,
            exp: 100,
            loot: ""
        });
        t_arr.push({
            name: "Guard",
            level: 21,
            exp: 88,
            loot: ""
        });
        t_arr.push({
            name: "Skeleton",
            level: 21,
            exp: 96,
            loot: ""
        });
        t_arr.push({
            name: "Yak",
            level: 22,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Skeleton",
            level: 22,
            exp: 116,
            loot: ""
        });
        t_arr.push({
            name: "Unicorn",
            level: 22,
            exp: 76,
            loot: ""
        });
        t_arr.push({
            name: "Pirate",
            level: 23,
            exp: 80,
            loot: ""
        });
        t_arr.push({
            name: "Khazard guard",
            level: 23,
            exp: 100,
            loot: ""
        });
        t_arr.push({
            name: "Gnome guard",
            level: 23,
            exp: 124,
            loot: ""
        });
        t_arr.push({
            name: "Experiment",
            level: 25,
            exp: 400,
            loot: ""
        });
        t_arr.push({
            name: "Skeleton",
            level: 25,
            exp: 112,
            loot: ""
        });
        t_arr.push({
            name: "Jail guard",
            level: 26,
            exp: 104,
            loot: ""
        });
        t_arr.push({
            name: "Pirate",
            level: 26,
            exp: 92,
            loot: ""
        });
        t_arr.push({
            name: "Giant bat",
            level: 27,
            exp: 128,
            loot: ""
        });
        t_arr.push({
            name: "Black unicorn",
            level: 27,
            exp: 116,
            loot: ""
        });
        t_arr.push({
            name: "Hobgoblin",
            level: 28,
            exp: 116,
            loot: ""
        });
        t_arr.push({
            name: "Hill giant",
            level: 28,
            exp: 140,
            loot: ""
        });
        t_arr.push({
            name: "Black knight",
            level: 33,
            exp: 168,
            loot: ""
        });
        t_arr.push({
            name: "Giant spider",
            level: 33,
            exp: 132,
            loot: ""
        });
        t_arr.push({
            name: "Deadly red spider",
            level: 34,
            exp: 140,
            loot: ""
        });
        t_arr.push({
            name: "White knight",
            level: 36,
            exp: 212,
            loot: ""
        });
        t_arr.push({
            name: "Scorpion",
            level: 37,
            exp: 148,
            loot: ""
        });
        t_arr.push({
            name: "Loar Shade",
            level: 40,
            exp: 156,
            loot: ""
        });
        t_arr.push({
            name: "Bandit",
            level: 41,
            exp: 120,
            loot: ""
        });
        t_arr.push({
            name: "Magic axe",
            level: 42,
            exp: 180,
            loot: ""
        });
        t_arr.push({
            name: "Moss giant",
            level: 42,
            exp: 240,
            loot: ""
        });
        t_arr.push({
            name: "Hobgoblin",
            level: 42,
            exp: 196,
            loot: ""
        });
        t_arr.push({
            name: "Jungle spider",
            level: 44,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Guard dog",
            level: 44,
            exp: 196,
            loot: ""
        });
        t_arr.push({
            name: "Skeleton",
            level: 45,
            exp: 236,
            loot: ""
        });
        t_arr.push({
            name: "Baby blue dragon",
            level: 48,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Chaos dwarf",
            level: 48,
            exp: 244,
            loot: ""
        });
        t_arr.push({
            name: "Shadow warrior",
            level: 48,
            exp: 272,
            loot: ""
        });
        t_arr.push({
            name: "Catablepon",
            level: 49,
            exp: 160,
            loot: ""
        });
        t_arr.push({
            name: "Giant Spider",
            level: 50,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Earth warrior",
            level: 51,
            exp: 216,
            loot: ""
        });
        t_arr.push({
            name: "Ogre",
            level: 53,
            exp: 240,
            loot: ""
        });
        t_arr.push({
            name: "Jogre",
            level: 53,
            exp: 240,
            loot: ""
        });
        t_arr.push({
            name: "Ice warrior",
            level: 57,
            exp: 236,
            loot: ""
        });
        t_arr.push({
            name: "Bandit (desert)",
            level: 57,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Scorpion",
            level: 59,
            exp: 220,
            loot: ""
        });
        t_arr.push({
            name: "Phrin Shade",
            level: 60,
            exp: 224,
            loot: ""
        });
        t_arr.push({
            name: "Vampire",
            level: 61,
            exp: 160,
            loot: ""
        });
        t_arr.push({
            name: "Poison Spider",
            level: 64,
            exp: 256,
            loot: ""
        });
        t_arr.push({
            name: "Otherworldly being",
            level: 64,
            exp: 264,
            loot: ""
        });
        t_arr.push({
            name: "Baby red dragon",
            level: 65,
            exp: 268,
            loot: ""
        });
        t_arr.push({
            name: "Mountain troll",
            level: 69,
            exp: 360,
            loot: ""
        });
        t_arr.push({
            name: "Shadow",
            level: 73,
            exp: 60,
            loot: ""
        });
        t_arr.push({
            name: "Dagannoth",
            level: 74,
            exp: 284,
            loot: ""
        });
        t_arr.push({
            name: "TzHaar-Hur",
            level: 74,
            exp: 320,
            loot: ""
        });
        t_arr.push({
            name: "Green dragon",
            level: 79,
            exp: 340,
            loot: ""
        });
        t_arr.push({
            name: "Riyl Shade",
            level: 80,
            exp: 296,
            loot: ""
        });
        t_arr.push({
            name: "Giant Skeleton",
            level: 80,
            exp: 284,
            loot: ""
        });
        t_arr.push({
            name: "Ankou",
            level: 82,
            exp: 260,
            loot: ""
        });
        t_arr.push({
            name: "Lesser demon",
            level: 82,
            exp: 316,
            loot: ""
        });
        t_arr.push({
            name: "Fire giant",
            level: 86,
            exp: 444,
            loot: ""
        });
        t_arr.push({
            name: "Monkey archer",
            level: 86,
            exp: 200,
            loot: ""
        });
        t_arr.push({
            name: "Werewolves",
            level: 88,
            exp: 400,
            loot: ""
        });
        t_arr.push({
            name: "Greater demon",
            level: 92,
            exp: 356,
            loot: ""
        });
        t_arr.push({
            name: "Dagannoth",
            level: 92,
            exp: 492,
            loot: ""
        });
        t_arr.push({
            name: "Asyn Shade",
            level: 100,
            exp: 368,
            loot: ""
        });
        t_arr.push({
            name: "TzHaar-Mej",
            level: 103,
            exp: 400,
            loot: ""
        });
        t_arr.push({
            name: "Blue dragon",
            level: 111,
            exp: 436,
            loot: ""
        });
        t_arr.push({
            name: "Suqah",
            level: 111,
            exp: 420,
            loot: ""
        });
        t_arr.push({
            name: "Fiyr Shade",
            level: 120,
            exp: 440,
            loot: ""
        });
        t_arr.push({
            name: "Abyssal Demon",
            level: 124,
            exp: 600,
            loot: ""
        });
        t_arr.push({
            name: "Bronze dragon",
            level: 131,
            exp: 488,
            loot: ""
        });
        t_arr.push({
            name: "TzHaar-Xil",
            level: 133,
            exp: 480,
            loot: ""
        });
        t_arr.push({
            name: "TzHaar-Ket",
            level: 149,
            exp: 560,
            loot: ""
        });
        t_arr.push({
            name: "Red dragon",
            level: 152,
            exp: 580,
            loot: ""
        });
        t_arr.push({
            name: "Monkey guard",
            level: 167,
            exp: 480,
            loot: ""
        });
        t_arr.push({
            name: "Black demon",
            level: 172,
            exp: 628,
            loot: ""
        });
        t_arr.push({
            name: "Iron dragon",
            level: 189,
            exp: 660,
            loot: ""
        });
        t_arr.push({
            name: "Iron dragon",
            level: 215,
            exp: 780,
            loot: ""
        });
        t_arr.push({
            name: "Black dragon",
            level: 227,
            exp: 796,
            loot: ""
        });
        t_arr.push({
            name: "Giant mole",
            level: 230,
            exp: 800,
            loot: ""
        });
        t_arr.push({
            name: "Steel dragon",
            level: 246,
            exp: 840,
            loot: ""
        });
        t_arr.push({
            name: "King Black Dragon",
            level: 276,
            exp: 960,
            loot: ""
        });
        t_arr.push({
            name: "Mithril dragon",
            level: 304,
            exp: 1020,
            loot: ""
        });
        t_arr.push({
            name: "Chaos elemental",
            level: 305,
            exp: 1000,
            loot: ""
        });
        t_arr.push({
            name: "Kalphite Queen",
            level: 333,
            exp: 1020,
            loot: ""
        });
        return t_arr;
    }

    function generateConstructionArray() {
        var t_arr = [];
        t_arr.push({
            name: "Crude Wooden Chair",
            unlocked: 1,
            exp: 58,
            materials: [{
                name: "Plank",
                count: 2
            },
                {
                    name: "Nails",
                    count: 2
                }
            ],
            material_cost: 200
        });
        t_arr.push({
            name: "Brown rug",
            unlocked: 2,
            exp: 30,
            materials: [{
                name: "Bolts of cloth",
                count: 2
            }],
            material_cost: 1300
        });
        t_arr.push({
            name: "Clay fireplace",
            unlocked: 3,
            exp: 30,
            materials: [{
                name: "Soft clay",
                count: 3
            }]
        });
        t_arr.push({
            name: "Wooden Larder",
            unlocked: 9,
            exp: 228,
            materials: [{
                name: "Plank",
                count: 8
            },
                {
                    name: "Nails",
                    count: 8
                }
            ],
            material_cost: 800
        });
        t_arr.push({
            name: "Wooden bench",
            unlocked: 10,
            exp: 115,
            materials: [
                {name: "Plank", count: 4},
                {
                    name: "Nails",
                    count: 4
                }
            ],
            material_cost: 400
        });
        t_arr.push({
            name: "Pond",
            unlocked: 10,
            exp: 100,
            materials: [{
                name: "Soft Clay",
                count: 10
            }]
        });
        t_arr.push({
            name: "Rug",
            unlocked: 13,
            exp: 60,
            materials: [{
                name: "Bolts of cloth",
                count: 4
            }],
            material_cost: 2600
        });
        t_arr.push({
            name: "Rocking chair",
            unlocked: 14,
            exp: 87,
            materials: [{
                name: "Plank",
                count: 3
            },
                {
                    name: "Nails",
                    count: 3
                }
            ],
            material_cost: 300
        });
        t_arr.push({
            name: "Oak wall decoration",
            unlocked: 16,
            exp: 120,
            materials: [
                {name: "Oak plank", count: 2}
            ],
            material_cost: 500
        });
        t_arr.push({
            name: "Oak chair",
            unlocked: 19,
            exp: 120,
            materials: [{
                name: "Oak plank",
                count: 2
            }],
            material_cost: 500
        });
        t_arr.push({
            name: "Oak bench",
            unlocked: 22,
            exp: 240,
            materials: [
                {name: "Oak plank", count: 4}
            ],
            material_cost: 1000
        });
        t_arr.push({
            name: "Oak armchair",
            unlocked: 26,
            exp: 180,
            materials: [{
                name: "Oak plank",
                count: 3
            }],
            material_cost: 750
        });
        t_arr.push({
            name: "Mithril armor",
            unlocked: 28,
            exp: 135,
            materials: [
                {name: "Oak plank", count: 2},
                {name: "Mithril full helm", count: 1},
                {name: "Mithril platebody", count: 1},
                {name: "Mithril plateskirt", count: 1}
            ],
            material_cost: 500
        });
        t_arr.push({
            name: "Adamant armor",
            unlocked: 28,
            exp: 150,
            materials: [
                {name: "Oak plank", count: 2},
                {name: "Adamant full helm", count: 1},
                {name: "Adamant platebody", count: 1},
                {name: "Adamant plateskirt", count: 1}
            ],
            material_cost: 500
        });
        t_arr.push({
            name: "Runite armor",
            unlocked: 28,
            exp: 165,
            materials: [
                {name: "Oak plank", count: 2},
                {name: "Rune full helm", count: 1},
                {name: "Rune platebody", count: 1},
                {name: "Rune plateskirt", count: 1}
            ],
            material_cost: 500
        });
        t_arr.push({
            name: "Oak bookcase",
            unlocked: 29,
            exp: 180,
            materials: [
                {name: "Oak plank", count: 3}
            ],
            material_cost: 750
        });
        t_arr.push({
            name: "Long Bone",
            unlocked: 30,
            exp: 1500
        });
        t_arr.push({
            name: "Curved Bone",
            unlocked: 30,
            exp: 2250
        });
        t_arr.push({
            name: "Carved oak bench",
            unlocked: 31,
            exp: 240,
            materials: [
                {name: "Oak plank", count: 4}
            ],
            material_cost: 1000
        });
        t_arr.push({
            name: "Carved oak table",
            unlocked: 31,
            exp: 360,
            materials: [
                {name: "Oak Plank", count: 6}
            ],
            material_cost: 1500
        });
        t_arr.push({
            name: "Oak larder",
            unlocked: 33,
            exp: 480,
            materials: [
                {name: "Oak Plank", count: 8}
            ],
            material_cost: 2000
        });
        t_arr.push({
            name: "Teak armchair",
            unlocked: 35,
            exp: 180,
            materials: [{
                name: "Teak plank",
                count: 2
            }],
            material_cost: 1000
        });
        t_arr.push({
            name: "Teak wall decoration",
            unlocked: 36,
            exp: 180,
            materials: [
                {name: "Teak plank", count: 2}
            ],
            material_cost: 1000
        });
        t_arr.push({
            name: "Teak dining table",
            unlocked: 38,
            exp: 360,
            materials: [{
                name: "Teak plank",
                count: 4
            }],
            material_cost: 2000
        });
        t_arr.push({
            name: "Teak dining bench",
            unlocked: 38,
            exp: 360,
            materials: [
                {name: "Teak plank", count: 4}
            ],
            material_cost: 2000
        });
        t_arr.push({
            name: "Mahogany bookcase",
            unlocked: 40,
            exp: 420,
            materials: [
                {name: "Mahogany plank", count: 3}
            ],
            material_cost: 4500
        });
        t_arr.push({
            name: "Teak larder",
            unlocked: 43,
            exp: 750,
            materials: [
                {name: "Teak plank", count: 8},
                {name: "Bolt of cloth", count: 2 }
            ],
            material_cost: 5300
        });
        t_arr.push({
            name: "Carved teak bench",
            unlocked: 44,
            exp: 360,
            materials: [
                {name: "Teak plank", count: 4}
            ],
            material_cost: 2000
        });
        t_arr.push({
            name: "Carved teak table",
            unlocked: 45,
            exp: 600,
            materials: [
                {name: "Teak plank", count: 6},
                {name: "Bolt of cloth", count: 4}
            ],
            material_cost: 5600
        });
        t_arr.push({
            name: "Mahogany armchair",
            unlocked: 50,
            exp: 280,
            materials: [{
                name: "Mahogany plank",
                count: 2
            }],
            material_cost: 3000
        });
        t_arr.push({
            name: "Teak kitchen table",
            unlocked: 52,
            exp: 270,
            materials: [
                {name: "Teak plank", count: 3}
            ],
            material_cost: 1500
        });
        t_arr.push({
            name: "Mahogany table",
            unlocked: 52,
            exp: 840,
            materials: [
                {name: "Mahogany plank", count: 6}
            ],
            material_cost: 9000
        });
        t_arr.push({
            name: "Mahogany bench",
            unlocked: 52,
            exp: 560,
            materials: [
                {name: "Mahogany plank", count: 4}
            ],
            material_cost: 6000
        });
        t_arr.push({
            name: "Oak ladder",
            unlocked: 68,
            exp: 300,
            materials: [
                {name: "Mahogany plank", count: 5}
            ],
            material_cost: 7500
        });
        t_arr.push({
            name: "Oak door",
            unlocked: 74,
            exp: 600,
            materials: [
                {name: "Oak plank", count: 10}
            ],
            material_cost: 2500
        });
        t_arr.push({
            name: "Teak ladder",
            unlocked: 78,
            exp: 450,
            materials: [
                {name: "Teak plank", count: 5}
            ],
            material_cost: 2500
        });
        t_arr.push({
            name: "Mahogany ladder",
            unlocked: 88,
            exp: 700,
            materials: [
                {name: "Mahogany plank", count: 5}
            ],
            material_cost: 7500
        });
        return t_arr;
    }

    function generateCookingArray() {
        var t_arr = [];
        t_arr.push({
            name: "Bread",
            unlocked: 1,
            exp: 40
        });
        t_arr.push({
            name: "Karambwan",
            unlocked: 1,
            exp: 190
        });
        t_arr.push({
            name: "Karambwanji",
            unlocked: 1,
            exp: 30
        });
        t_arr.push({
            name: "Sardine",
            unlocked: 1,
            exp: 40
        });
        t_arr.push({
            name: "Meat",
            unlocked: 1,
            exp: 30
        });
        t_arr.push({
            name: "Anchovies",
            unlocked: 1,
            exp: 30
        });
        t_arr.push({
            name: "Shrimp",
            unlocked: 1,
            exp: 30
        });
        t_arr.push({
            name: "Herring",
            unlocked: 5,
            exp: 50
        });
        t_arr.push({
            name: "Baked potato",
            unlocked: 7,
            exp: 15
        });
        t_arr.push({
            name: "Redberry Pie",
            unlocked: 10,
            exp: 78
        });
        t_arr.push({
            name: "Mackerel",
            unlocked: 10,
            exp: 60
        });
        t_arr.push({
            name: "Trout",
            unlocked: 15,
            exp: 70
        });
        t_arr.push({
            name: "Cod",
            unlocked: 18,
            exp: 75
        });
        t_arr.push({
            name: "Pike",
            unlocked: 20,
            exp: 80
        });
        t_arr.push({
            name: "Meat pie",
            unlocked: 20,
            exp: 110
        });
        t_arr.push({
            name: "Pot of cream",
            unlocked: 21,
            exp: 18
        });
        t_arr.push({
            name: "Sweetcorn",
            unlocked: 21,
            exp: 104
        });
        t_arr.push({
            name: "Stew",
            unlocked: 25,
            exp: 117
        });
        t_arr.push({
            name: "Salmon",
            unlocked: 25,
            exp: 90
        });
        t_arr.push({
            name: "Slimy eel",
            unlocked: 28,
            exp: 95
        });
        t_arr.push({
            name: "Mud Pie",
            unlocked: 29,
            exp: 128
        });
        t_arr.push({
            name: "Tuna",
            unlocked: 30,
            exp: 100
        });
        t_arr.push({
            name: "Apple Pie",
            unlocked: 30,
            exp: 130
        });
        t_arr.push({
            name: "Garden Pie",
            unlocked: 34,
            exp: 138
        });
        t_arr.push({
            name: "Wine",
            unlocked: 35,
            exp: 200
        });
        t_arr.push({
            name: "Plain pizza",
            unlocked: 35,
            exp: 143
        });
        t_arr.push({
            name: "Rainbow Fish",
            unlocked: 35,
            exp: 110
        });
        t_arr.push({
            name: "Pat of butter",
            unlocked: 38,
            exp: 40
        });
        t_arr.push({
            name: "Cave eel",
            unlocked: 38,
            exp: 115
        });
        t_arr.push({
            name: "Potato with butter",
            unlocked: 39,
            exp: 55
        });
        t_arr.push({
            name: "Lobster",
            unlocked: 40,
            exp: 120
        });
        t_arr.push({
            name: "Cake",
            unlocked: 40,
            exp: 180
        });
        t_arr.push({
            name: "Chilli Potato",
            unlocked: 41,
            exp: 136
        });
        t_arr.push({
            name: "Bass",
            unlocked: 43,
            exp: 130
        });
        t_arr.push({
            name: "Meat pizza",
            unlocked: 45,
            exp: 169
        });
        t_arr.push({
            name: "Swordfish",
            unlocked: 45,
            exp: 140
        });
        t_arr.push({
            name: "Fish Pie",
            unlocked: 47,
            exp: 164
        });
        t_arr.push({
            name: "Potato with cheese",
            unlocked: 47,
            exp: 95
        });
        t_arr.push({
            name: "Cheese",
            unlocked: 47,
            exp: 95
        });
        t_arr.push({
            name: "Chocolate cake",
            unlocked: 50,
            exp: 30
        });
        t_arr.push({
            name: "Egg Potato",
            unlocked: 51,
            exp: 191
        });
        t_arr.push({
            name: "Lava eel",
            unlocked: 53,
            exp: 140
        });
        t_arr.push({
            name: "Anchovy pizza",
            unlocked: 55,
            exp: 182
        });
        t_arr.push({
            name: "Curry",
            unlocked: 60,
            exp: 280
        });
        t_arr.push({
            name: "Monkfish",
            unlocked: 62,
            exp: 150
        });
        t_arr.push({
            name: "Mushroom Potato",
            unlocked: 64,
            exp: 230
        });
        t_arr.push({
            name: "Pineapple pizza",
            unlocked: 65,
            exp: 195
        });
        t_arr.push({
            name: "Wine of zamorak",
            unlocked: 65,
            exp: 200
        });
        t_arr.push({
            name: "Tuna Potato",
            unlocked: 68,
            exp: 310
        });
        t_arr.push({
            name: "Admiral Pie",
            unlocked: 70,
            exp: 210
        });
        t_arr.push({
            name: "Shark",
            unlocked: 80,
            exp: 210
        });
        t_arr.push({
            name: "Sea turtle",
            unlocked: 82,
            exp: 212
        });
        t_arr.push({
            name: "Wild Pie",
            unlocked: 85,
            exp: 240
        });
        t_arr.push({
            name: "Manta ray",
            unlocked: 91,
            exp: 216
        });
        t_arr.push({
            name: "Summer Pie",
            unlocked: 95,
            exp: 270
        });
        return t_arr;
    }

    function generateCraftingArray() {
        var t_arr = [];
        t_arr.push({
            name: "Ball of wool",
            unlocked: 1,
            exp: 2.5,
            materials: [
                {name: "Wool", count: 1}
            ]
        });
        t_arr.push({
            name: "Bow string",
            unlocked: 10,
            exp: 15,
            materials: [
                {name: "Flax", count: 1}
            ]
        });
        t_arr.push({
            name: "Crossbow string",
            unlocked: 10,
            exp: 15,
            materials: [
                {name: "Sinew", count: 1}
            ]
        });
        t_arr.push({
            name: "Crossbow string",
            unlocked: 10,
            exp: 15,
            materials: [
                {name: "Roots", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic string",
            unlocked: 19,
            exp: 30,
            materials: [
                {name: "Magic roots", count: 1}
            ]
        });
        t_arr.push({
            name: "Rope",
            unlocked: 30,
            exp: 25,
            materials: [
                {name: "Hair", count: 1}
            ]
        });
        t_arr.push({
            name: "Strip of cloth",
            unlocked: 10,
            exp: 12,
            materials: [
                {name: "Ball of wool", count: 4}
            ]
        });
        t_arr.push({
            name: "Empty sack",
            unlocked: 21,
            exp: 38,
            materials: [
                {name: "Jute fibre", count: 4}
            ]
        });
        t_arr.push({
            name: "Basket",
            unlocked: 36,
            exp: 56,
            materials: [
                {name: "Willow branch", count: 6}
            ]
        });
        t_arr.push({
            name: "Pot",
            unlocked: 1,
            exp: 12.6,
            materials: [
                {name: "Soft clay", count: 1}
            ]
        });
        t_arr.push({
            name: "Pie dish",
            unlocked: 7,
            exp: 25,
            materials: [
                {name: "Soft clay", count: 1}
            ]
        });
        t_arr.push({
            name: "Bowl",
            unlocked: 8,
            exp: 32,
            materials: [
                {name: "Soft clay", count: 1}
            ]
        });
        t_arr.push({
            name: "Empty plant pot",
            unlocked: 19,
            exp: 37.5,
            materials: [
                {name: "Soft clay", count: 1}
            ]
        });
        t_arr.push({
            name: "Pot lid",
            unlocked: 25,
            exp: 40,
            materials: [
                {name: "Soft clay", count: 1}
            ]
        });
        t_arr.push({
            name: "Leather gloves",
            unlocked: 1,
            exp: 13.8,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Leather boots",
            unlocked: 7,
            exp: 16.25,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Leather cowl",
            unlocked: 9,
            exp: 18.5,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Leather vambraces",
            unlocked: 11,
            exp: 22,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Leather body",
            unlocked: 14,
            exp: 25,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Leather chaps",
            unlocked: 18,
            exp: 27,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Hardleather body",
            unlocked: 28,
            exp: 35,
            materials: [
                {name: "Hard leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Coif",
            unlocked: 38,
            exp: 37,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Studded body",
            unlocked: 41,
            exp: 40,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Studded chaps",
            unlocked: 44,
            exp: 42,
            materials: [
                {name: "Soft leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Green d'hide vamb",
            unlocked: 57,
            exp: 62,
            materials: [
                {name: "Green dragon leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Green d'hide chaps",
            unlocked: 60,
            exp: 124,
            materials: [
                {name: "Green dragon leather", count: 2}
            ]
        });
        t_arr.push({
            name: "Green d'hide body",
            unlocked: 63,
            exp: 186,
            materials: [
                {name: "Green dragon leather", count: 3}
            ]
        });
        t_arr.push({
            name: "Blue d'hide vamb",
            unlocked: 66,
            exp: 70,
            materials: [
                {name: "Blue dragon leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Blue d'hide chaps",
            unlocked: 68,
            exp: 140,
            materials: [
                {name: "Blue dragon leather", count: 2}
            ]
        });
        t_arr.push({
            name: "Blue d'hide body",
            unlocked: 71,
            exp: 210,
            materials: [
                {name: "Blue dragon leather", count: 3}
            ]
        });
        t_arr.push({
            name: "Red d'hide vamb",
            unlocked: 73,
            exp: 78,
            materials: [
                {name: "Red dragon leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Red d'hide chaps",
            unlocked: 75,
            exp: 156,
            materials: [
                {name: "Red dragon leather", count: 2}
            ]
        });
        t_arr.push({
            name: "Red d'hide body",
            unlocked: 77,
            exp: 234,
            materials: [
                {name: "Red dragon leather", count: 3}
            ]
        });
        t_arr.push({
            name: "Black d'hide vamb",
            unlocked: 79,
            exp: 86,
            materials: [
                {name: "Black dragon leather", count: 1}
            ]
        });
        t_arr.push({
            name: "Black d'hide chaps",
            unlocked: 82,
            exp: 172,
            materials: [
                {name: "Black dragon leather", count: 2}
            ]
        });
        t_arr.push({
            name: "Black d'hide body",
            unlocked: 84,
            exp: 258,
            materials: [
                {name: "Black dragon leather", count: 3}
            ]
        });
        t_arr.push({
            name: "Snakeskin boots",
            unlocked: 45,
            exp: 30,
            materials: [
                {name: "Snakeskin", count: 6}
            ]
        });
        t_arr.push({
            name: "Snakeskin vambraces",
            unlocked: 47,
            exp: 35,
            materials: [
                {name: "Snakeskin", count: 8}
            ]
        });
        t_arr.push({
            name: "Snakeskin bandana",
            unlocked: 48,
            exp: 45,
            materials: [
                {name: "Snakeskin", count: 5}
            ]
        });
        t_arr.push({
            name: "Snakeskin chaps",
            unlocked: 51,
            exp: 50,
            materials: [
                {name: "Snakeskin", count: 12}
            ]
        });
        t_arr.push({
            name: "Snakeskin body",
            unlocked: 53,
            exp: 55,
            materials: [
                {name: "Snakeskin", count: 15}
            ]
        });
        t_arr.push({
            name: "Yak-hide armour (legs)",
            unlocked: 43,
            exp: 32,
            materials: [
                {name: "Yak-hide", count: 1}
            ]
        });
        t_arr.push({
            name: "Yak-hide armour (top)",
            unlocked: 46,
            exp: 32,
            materials: [
                {name: "Yak-hide", count: 2}
            ]
        });
        t_arr.push({
            name: "Beer glass",
            unlocked: 1,
            exp: 17.5,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Candle lantern",
            unlocked: 4,
            exp: 19,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Oil lamp",
            unlocked: 12,
            exp: 25,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Vial",
            unlocked: 33,
            exp: 35,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Fishbowl",
            unlocked: 42,
            exp: 42.5,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Unpowered orb",
            unlocked: 46,
            exp: 52.5,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Lantern lens",
            unlocked: 49,
            exp: 55,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Light orb",
            unlocked: 87,
            exp: 70,
            materials: [
                {name: "Molten glass", count: 1}
            ]
        });
        t_arr.push({
            name: "Unstrung symbol",
            unlocked: 16,
            exp: 50,
            materials: [
                {name: "Silver bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Unstrung emblem",
            unlocked: 17,
            exp: 50,
            materials: [
                {name: "Silver bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Tiara",
            unlocked: 23,
            exp: 52.5,
            materials: [
                {name: "Silver bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Silver bolts",
            unlocked: 22,
            exp: 50,
            materials: [
                {name: "Silver bar", count: 1},
                {name: "Feather", count: 10}
            ]
        });
        t_arr.push({
            name: "Water battlestaff",
            unlocked: 54,
            exp: 100,
            materials: [
                {name: "Water orb", count: 1},
                {name: "Battlestaff", count: 1}
            ]
        });
        t_arr.push({
            name: "Earth battlestaff",
            unlocked: 58,
            exp: 112.5,
            materials: [
                {name: "Earth orb", count: 1},
                {name: "Battlestaff", count: 1}
            ]
        });
        t_arr.push({
            name: "Fire battlestaff",
            unlocked: 62,
            exp: 125,
            materials: [
                {name: "Fire orb", count: 1},
                {name: "Battlestaff", count: 1}
            ]
        });
        t_arr.push({
            name: "Air battlestaff",
            unlocked: 66,
            exp: 137.5,
            materials: [
                {name: "Air orb", count: 1},
                {name: "Battlestaff", count: 1}
            ]
        });
        t_arr.push({
            name: "Opal",
            unlocked: 1,
            exp: 15,
            materials: [
                {name: "Uncut opal", count: 1}
            ]
        });
        t_arr.push({
            name: "Jade",
            unlocked: 13,
            exp: 20,
            materials: [
                {name: "Uncut jade", count: 1}
            ]
        });
        t_arr.push({
            name: "Red topaz",
            unlocked: 16,
            exp: 25,
            materials: [
                {name: "Uncut red topaz", count: 1}
            ]
        });
        t_arr.push({
            name: "Sapphire",
            unlocked: 20,
            exp: 50,
            materials: [
                {name: "Uncut sapphire", count: 1}
            ]
        });
        t_arr.push({
            name: "Emerald",
            unlocked: 27,
            exp: 67.5,
            materials: [
                {name: "Uncut emerald", count: 1}
            ]
        });
        t_arr.push({
            name: "Ruby",
            unlocked: 34,
            exp: 85,
            materials: [
                {name: "Uncut ruby", count: 1}
            ]
        });
        t_arr.push({
            name: "Diamond",
            unlocked: 43,
            exp: 107.5,
            materials: [
                {name: "Uncut diamond", count: 1}
            ]
        });
        t_arr.push({
            name: "Dragonstone",
            unlocked: 55,
            exp: 137.5,
            materials: [
                {name: "Uncut dragonstone", count: 1}
            ]
        });
        t_arr.push({
            name: "Onyx",
            unlocked: 67,
            exp: 167.55,
            materials: [
                {name: "Uncut onyx", count: 1}
            ]
        });
        t_arr.push({
            name: "Gold ring",
            unlocked: 5,
            exp: 15,
            materials: [
                {name: "Gold bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Gold necklace",
            unlocked: 6,
            exp: 20,
            materials: [
                {name: "Gold bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Gold bracelet",
            unlocked: 7,
            exp: 25,
            materials: [
                {name: "Gold bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Gold amulet",
            unlocked: 8,
            exp: 30,
            materials: [
                {name: "Gold bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Sapphire ring",
            unlocked: 20,
            exp: 40,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Sapphire", count: 1}
            ]
        });
        t_arr.push({
            name: "Sapphire necklace",
            unlocked: 22,
            exp: 55,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Sapphire", count: 1}
            ]
        });
        t_arr.push({
            name: "Sapphire bracelet",
            unlocked: 23,
            exp: 60,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Sapphire", count: 1}
            ]
        });
        t_arr.push({
            name: "Sapphire amulet",
            unlocked: 24,
            exp: 65,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Sapphire", count: 1}
            ]
        });
        t_arr.push({
            name: "Emerald ring",
            unlocked: 27,
            exp: 55,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Emerald", count: 1}
            ]
        });
        t_arr.push({
            name: "Emerald necklace",
            unlocked: 29,
            exp: 60,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Emerald", count: 1}
            ]
        });
        t_arr.push({
            name: "Emerald bracelet",
            unlocked: 30,
            exp: 65,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Emerald", count: 1}
            ]
        });
        t_arr.push({
            name: "Emerald amulet",
            unlocked: 31,
            exp: 70,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Emerald", count: 1}
            ]
        });
        t_arr.push({
            name: "Ruby ring",
            unlocked: 34,
            exp: 70,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Ruby", count: 1}
            ]
        });
        t_arr.push({
            name: "Ruby necklace",
            unlocked: 40,
            exp: 75,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Ruby", count: 1}
            ]
        });
        t_arr.push({
            name: "Ruby bracelet",
            unlocked: 42,
            exp: 80,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Ruby", count: 1}
            ]
        });
        t_arr.push({
            name: "Ruby amulet",
            unlocked: 50,
            exp: 85,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Ruby", count: 1}
            ]
        });
        t_arr.push({
            name: "Diamond ring",
            unlocked: 43,
            exp: 83,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Diamond", count: 1}
            ]
        });
        t_arr.push({
            name: "Diamond necklace",
            unlocked: 56,
            exp: 90,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Diamond", count: 1}
            ]
        });
        t_arr.push({
            name: "Diamond bracelet",
            unlocked: 58,
            exp: 95,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Diamond", count: 1}
            ]
        });
        t_arr.push({
            name: "Diamond amulet",
            unlocked: 70,
            exp: 100,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Diamond", count: 1}
            ]
        });
        t_arr.push({
            name: "Dragonstone ring",
            unlocked: 55,
            exp: 100,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Dragonstone", count: 1}
            ]
        });
        t_arr.push({
            name: "Dragonstone necklace",
            unlocked: 72,
            exp: 105,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Dragonstone", count: 1}
            ]
        });
        t_arr.push({
            name: "Dragonstone bracelet",
            unlocked: 74,
            exp: 110,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Dragonstone", count: 1}
            ]
        });
        t_arr.push({
            name: "Dragonstone amulet",
            unlocked: 80,
            exp: 150,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Dragonstone", count: 1}
            ]
        });
        t_arr.push({
            name: "Onyx ring",
            unlocked: 67,
            exp: 115,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Onyx", count: 1}
            ]
        });
        t_arr.push({
            name: "Onyx necklace",
            unlocked: 82,
            exp: 120,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Onyx", count: 1}
            ]
        });
        t_arr.push({
            name: "Onyx bracelet",
            unlocked: 84,
            exp: 125,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Onyx", count: 1}
            ]
        });
        t_arr.push({
            name: "Onyx amulet",
            unlocked: 90,
            exp: 165,
            materials: [
                {name: "Gold bar", count: 1},
                {name: "Onyx", count: 1}
            ]
        });
        return t_arr;
    }

    function generateFarmingArray() {
        var t_arr = [];

        t_arr.push({
            name: "Potato",
            unlocked: 1,
            exp: 98,
            type: "Allotment"
        });
        t_arr.push({
            name: "Onion",
            unlocked: 5,
            exp: 114.5,
            type: "Allotment"
        });
        t_arr.push({
            name: "Cabbage",
            unlocked: 7,
            exp: 125,
            type: "Allotment"
        });
        t_arr.push({
            name: "Tomato",
            unlocked: 12,
            exp: 152.5,
            type: "Allotment"
        });
        t_arr.push({
            name: "Sweetcorn",
            unlocked: 20,
            exp: 207,
            type: "Allotment"
        });
        t_arr.push({
            name: "Strawberry",
            unlocked: 31,
            exp: 316,
            type: "Allotment"
        });
        t_arr.push({
            name: "Watermelon",
            unlocked: 47,
            exp: 593.5,
            type: "Allotment"
        });
        t_arr.push({
            name: "Marigold",
            unlocked: 2,
            exp: 55.5,
            type: "Flowers"
        });
        t_arr.push({
            name: "Rosemary",
            unlocked: 11,
            exp: 78.5,
            type: "Flowers"
        });
        t_arr.push({
            name: "Nasturtium",
            unlocked: 24,
            exp: 130.5,
            type: "Flowers"
        });
        t_arr.push({
            name: "Woad",
            unlocked: 25,
            exp: 136,
            type: "Flowers"
        });
        t_arr.push({
            name: "Limpwurt",
            unlocked: 1,
            exp: 98,
            type: "Flowers"
        });
        t_arr.push({
            name: "Barley",
            unlocked: 3,
            exp: 103.5,
            type: "Hops"
        });
        t_arr.push({
            name: "Hammerstone",
            unlocked: 4,
            exp: 109,
            type: "Hops"
        });
        t_arr.push({
            name: "Asgarnian",
            unlocked: 8,
            exp: 130.9,
            type: "Hops"
        });
        t_arr.push({
            name: "Jute",
            unlocked: 13,
            exp: 158,
            type: "Hops"
        });
        t_arr.push({
            name: "Yanillian",
            unlocked: 16,
            exp: 174.5,
            type: "Hops"
        });
        t_arr.push({
            name: "Krandorian",
            unlocked: 21,
            exp: 212.5,
            type: "Hops"
        });
        t_arr.push({
            name: "Wildblood",
            unlocked: 28,
            exp: 283,
            type: "Hops"
        });
        t_arr.push({
            name: "Redberry",
            unlocked: 10,
            exp: 93.5,
            type: "Bush"
        });
        t_arr.push({
            name: "Cadavaberry",
            unlocked: 22,
            exp: 148.5,
            type: "Bush"
        });
        t_arr.push({
            name: "Dwellberry",
            unlocked: 36,
            exp: 257,
            type: "Bush"
        });
        t_arr.push({
            name: "Jangerberry",
            unlocked: 48,
            exp: 411,
            type: "Bush"
        });
        t_arr.push({
            name: "Whiteberry",
            unlocked: 59,
            exp: 631.5,
            type: "Bush"
        });
        t_arr.push({
            name: "Poison ivy",
            unlocked: 70,
            exp: 975,
            type: "Bush"
        });
        t_arr.push({
            name: "Acorn",
            unlocked: 15,
            exp: 481.3,
            type: "Tree"
        });
        t_arr.push({
            name: "Willow",
            unlocked: 30,
            exp: 1481.5,
            type: "Tree"
        });
        t_arr.push({
            name: "Maple",
            unlocked: 45,
            exp: 3448.4,
            type: "Tree"
        });
        t_arr.push({
            name: "Yew",
            unlocked: 60,
            exp: 7150.9,
            type: "Tree"
        });
        t_arr.push({
            name: "Magic",
            unlocked: 75,
            exp: 13913.8,
            type: "Tree"
        });
        t_arr.push({
            name: "Apple tree",
            unlocked: 27,
            exp: 1272.5,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Banana tree",
            unlocked: 33,
            exp: 1841.5,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Orange tree",
            unlocked: 39,
            exp: 2586.7,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Curry tree",
            unlocked: 42,
            exp: 3036.9,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Pineapple",
            unlocked: 51,
            exp: 4791.7,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Papaya tree",
            unlocked: 57,
            exp: 6380.4,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Palm tree",
            unlocked: 68,
            exp: 10509.6,
            type: "Fruit Tree"
        });
        t_arr.push({
            name: "Guam",
            unlocked: 9,
            exp: 98.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Marrentill",
            unlocked: 14,
            exp: 118.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Tarromin",
            unlocked: 19,
            exp: 142,
            type: "Herbs"
        });
        t_arr.push({
            name: "Harralander",
            unlocked: 26,
            exp: 189.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Gout tuber",
            unlocked: 29,
            exp: 420,
            type: "Herbs"
        });
        t_arr.push({
            name: "Ranarr",
            unlocked: 32,
            exp: 240.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Toadflax",
            unlocked: 38,
            exp: 303.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Irit",
            unlocked: 44,
            exp: 382.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Avantoe",
            unlocked: 50,
            exp: 485,
            type: "Herbs"
        });
        t_arr.push({
            name: "Kwuarm",
            unlocked: 56,
            exp: 615,
            type: "Herbs"
        });
        t_arr.push({
            name: "Snapdragon",
            unlocked: 62,
            exp: 777,
            type: "Herbs"
        });
        t_arr.push({
            name: "Cadantine",
            unlocked: 67,
            exp: 946.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Lantadyme",
            unlocked: 73,
            exp: 1195,
            type: "Herbs"
        });
        t_arr.push({
            name: "Dwarf weed",
            unlocked: 79,
            exp: 1514.5,
            type: "Herbs"
        });
        t_arr.push({
            name: "Torstol",
            unlocked: 85,
            exp: 1771,
            type: "Herbs"
        });
        t_arr.push({
            name: "Mushroom spore",
            unlocked: 53,
            exp: 407.7,
            type: "Special"
        });
        t_arr.push({
            name: "Cactus",
            unlocked: 55,
            exp: 515.5,
            type: "Special"
        });
        t_arr.push({
            name: "Belladonna",
            unlocked: 63,
            exp: 603,
            type: "Special"
        });
        t_arr.push({
            name: "Calquat tree",
            unlocked: 72,
            exp: 12516.5,
            type: "Special"
        });
        t_arr.push({
            name: "Spirit",
            unlocked: 83,
            exp: 19501.3,
            type: "Special"
        });

        return t_arr;
    }

    function generateFiremakingArray() {
        var t_arr = [];
        t_arr.push({
            name: "Normal",
            unlocked: 1,
            exp: 40,
            materials: [
                {name: "Logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Achey tree",
            unlocked: 1,
            exp: 40,
            materials: [
                {name: "Achey tree logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Oak",
            unlocked: 15,
            exp: 60,
            materials: [
                {name: "Oak logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Willow",
            unlocked: 30,
            exp: 90,
            materials: [
                {name: "Willow logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Teak",
            unlocked: 35,
            exp: 105,
            materials: [
                {name: "Teak logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Arctic pine",
            unlocked: 42,
            exp: 125,
            materials: [
                {name: "Arctic pine logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Maple",
            unlocked: 45,
            exp: 135,
            materials: [
                {name: "Maple logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Mahogany",
            unlocked: 50,
            exp: 157.5,
            materials: [
                {name: "Mahogany logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Yew",
            unlocked: 60,
            exp: 202.5,
            materials: [
                {name: "Yew logs", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic",
            unlocked: 75,
            exp: 303.8,
            materials: [
                {name: "Magic logs", count: 1}
            ]
        });

        return t_arr;
    }

    function generateFishingArray() {
        var t_arr = [];
        t_arr.push({
            name: "Shrimp",
            unlocked: 1,
            exp: 10
        });
        t_arr.push({
            name: "Karambwanji",
            unlocked: 5,
            exp: 5
        });
        t_arr.push({
            name: "Sardine",
            unlocked: 5,
            exp: 20
        });
        t_arr.push({
            name: "Herring",
            unlocked: 10,
            exp: 30
        });
        t_arr.push({
            name: "Anchovy",
            unlocked: 15,
            exp: 40
        });
        t_arr.push({
            name: "Mackerel",
            unlocked: 16,
            exp: 20
        });
        t_arr.push({
            name: "Trout",
            unlocked: 20,
            exp: 50
        });
        t_arr.push({
            name: "Cod",
            unlocked: 23,
            exp: 45
        });
        t_arr.push({
            name: "Pike",
            unlocked: 25,
            exp: 60
        });
        t_arr.push({
            name: "Slimey Eel",
            unlocked: 28,
            exp: 65
        });
        t_arr.push({
            name: "Salmon",
            unlocked: 30,
            exp: 70
        });
        t_arr.push({
            name: "Giant frogspawn",
            unlocked: 33,
            exp: 75
        });
        t_arr.push({
            name: "Tuna",
            unlocked: 35,
            exp: 80
        });
        t_arr.push({
            name: "Rainbow fish",
            unlocked: 38,
            exp: 80
        });
        t_arr.push({
            name: "Lobster",
            unlocked: 40,
            exp: 90
        });
        t_arr.push({
            name: "Bass",
            unlocked: 46,
            exp: 100
        });
        t_arr.push({
            name: "Swordfish",
            unlocked: 50,
            exp: 100
        });
        t_arr.push({
            name: "Lava eel",
            unlocked: 53,
            exp: 60
        });
        t_arr.push({
            name: "Monkfish",
            unlocked: 62,
            exp: 120
        });
        t_arr.push({
            name: "Karambwan",
            unlocked: 65,
            exp: 105
        });
        t_arr.push({
            name: "Shark",
            unlocked: 76,
            exp: 110
        });
        t_arr.push({
            name: "Sea turtle",
            unlocked: 79,
            exp: 38
        });
        t_arr.push({
            name: "Manta ray",
            unlocked: 81,
            exp: 46
        });
        return t_arr;
    }

    function generateFletchingArray() {
        var t_arr = [];

        t_arr.push({
            name: "Arrow shafts",
            unlocked: 1,
            exp: 5,
            materials: [
                {name: "Normal log", count: 1}
            ]
        });
        t_arr.push({
            name: "Shortbow (u)",
            unlocked: 5,
            exp: 5,
            materials: [
                {name: "Normal log", count: 1}
            ]
        });
        t_arr.push({
            name: "Shortbow",
            unlocked: 5,
            exp: 10,
            materials: [
                {name: "Normal log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Longbow (u)",
            unlocked: 10,
            exp: 10,
            materials: [
                {name: "Normal log", count: 1}
            ]
        });
        t_arr.push({
            name: "Longbow",
            unlocked: 10,
            exp: 20,
            materials: [
                {name: "Normal log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Oak shortbow (u)",
            unlocked: 20,
            exp: 16.5,
            materials: [
                {name: "Oak log", count: 1}
            ]
        });
        t_arr.push({
            name: "Oak shortbow",
            unlocked: 20,
            exp: 33,
            materials: [
                {name: "Oak log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Oak longbow (u)",
            unlocked: 25,
            exp: 25,
            materials: [
                {name: "Oak log", count: 1}
            ]
        });
        t_arr.push({
            name: "Oak longbow",
            unlocked: 25,
            exp: 50,
            materials: [
                {name: "Oak log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Willow shortbow (u)",
            unlocked: 35,
            exp: 33.3,
            materials: [
                {name: "Willow log", count: 1}
            ]
        });
        t_arr.push({
            name: "Willow shortbow",
            unlocked: 35,
            exp: 66.6,
            materials: [
                {name: "Willow log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Willow longbow (u)",
            unlocked: 40,
            exp: 41.5,
            materials: [
                {name: "Willow log", count: 1}
            ]
        });
        t_arr.push({
            name: "Willow longbow",
            unlocked: 40,
            exp: 83,
            materials: [
                {name: "Willow log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Maple shortbow (u)",
            unlocked: 50,
            exp: 50,
            materials: [
                {name: "Maple log", count: 1}
            ]
        });
        t_arr.push({
            name: "Maple shortbow",
            unlocked: 50,
            exp: 100,
            materials: [
                {name: "Maple log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Maple longbow (u)",
            unlocked: 55,
            exp: 58.3,
            materials: [
                {name: "Maple log", count: 1}
            ]
        });
        t_arr.push({
            name: "Maple longbow",
            unlocked: 55,
            exp: 116.6,
            materials: [
                {name: "Maple log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Yew shortbow (u)",
            unlocked: 65,
            exp: 67.5,
            materials: [
                {name: "Yew log", count: 1}
            ]
        });
        t_arr.push({
            name: "Yew shortbow",
            unlocked: 65,
            exp: 135,
            materials: [
                {name: "Yew log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Yew longbow (u)",
            unlocked: 70,
            exp: 75,
            materials: [
                {name: "Yew log", count: 1}
            ]
        });
        t_arr.push({
            name: "Yew longbow",
            unlocked: 70,
            exp: 150,
            materials: [
                {name: "Yew log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic shortbow (u)",
            unlocked: 80,
            exp: 83.3,
            materials: [
                {name: "Magic log", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic shortbow",
            unlocked: 80,
            exp: 166.6,
            materials: [
                {name: "Magic log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic longbow (u)",
            unlocked: 85,
            exp: 91.5,
            materials: [
                {name: "Magic log", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic longbow",
            unlocked: 85,
            exp: 183,
            materials: [
                {name: "Magic log", count: 1},
                {name: "Bow string", count: 1}
            ]
        });

        return t_arr;
    }

    function generateHerbloreArray() {
        var t_arr = [];

        t_arr.push({
            name: "Guam leaf",
            unlocked: 3,
            exp: 2.5,
            materials: [
                {name: "Grimy guam leaf", count: 1}
            ]
        });
        t_arr.push({
            name: "Marrentill",
            unlocked: 5,
            exp: 3.8,
            materials: [
                {name: "Grimy marrentill", count: 1}
            ]
        });
        t_arr.push({
            name: "Tarromin",
            unlocked: 11,
            exp: 5,
            materials: [
                {name: "Grimy tarromin", count: 1}
            ]
        });
        t_arr.push({
            name: "Harralander",
            unlocked: 20,
            exp: 6.3,
            materials: [
                {name: "Grimy harralander", count: 1}
            ]
        });
        t_arr.push({
            name: "Ranarr weed",
            unlocked: 25,
            exp: 7.5,
            materials: [
                {name: "Grimy ranarr weed", count: 1}
            ]
        });
        t_arr.push({
            name: "Toadflax",
            unlocked: 30,
            exp: 8,
            materials: [
                {name: "Grimy toadflax", count: 1}
            ]
        });
        t_arr.push({
            name: "Irit leaf",
            unlocked: 40,
            exp: 8.8,
            materials: [
                {name: "Grimy irit leaf", count: 1}
            ]
        });
        t_arr.push({
            name: "Avantoe",
            unlocked: 40,
            exp: 10,
            materials: [
                {name: "Grimy avantoe", count: 1}
            ]
        });
        t_arr.push({
            name: "Kwuarm",
            unlocked: 54,
            exp: 11.3,
            materials: [
                {name: "Grimy kwuarm", count: 1}
            ]
        });
        t_arr.push({
            name: "Snapdragon",
            unlocked: 65,
            exp: 11.8,
            materials: [
                {name: "Grimy snapdragon", count: 1}
            ]
        });
        t_arr.push({
            name: "Cadantine",
            unlocked: 65,
            exp: 12.5,
            materials: [
                {name: "Grimy cadantine", count: 1}
            ]
        });
        t_arr.push({
            name: "Lantadyme",
            unlocked: 67,
            exp: 13.1,
            materials: [
                {name: "Grimy lantadyme", count: 1}
            ]
        });
        t_arr.push({
            name: "Dwarf weed",
            unlocked: 70,
            exp: 13.8,
            materials: [
                {name: "Grimy dwarf weed", count: 1}
            ]
        });
        t_arr.push({
            name: "Torstol",
            unlocked: 75,
            exp: 15,
            materials: [
                {name: "Grimy torstol", count: 1}
            ]
        });
        t_arr.push({
            name: "Attack potion",
            unlocked: 3,
            exp: 25,
            materials: [
                {name: "Guam leaf", count: 1},
                {name: "Eye of newt", count: 1}
            ]
        });
        t_arr.push({
            name: "Antipoison",
            unlocked: 5,
            exp: 37.5,
            materials: [
                {name: "Marrentill", count: 1},
                {name: "Unicorn horn dust", count: 1}
            ]
        });
        t_arr.push({
            name: "Relicym's balm",
            unlocked: 8,
            exp: 40,
            materials: [
                {name: "Rogue's purse", count: 1},
                {name: "Snake weed", count: 1}
            ]
        });
        t_arr.push({
            name: "Strength potion",
            unlocked: 12,
            exp: 50,
            materials: [
                {name: "Tarromin", count: 1},
                {name: "Limpwurt root", count: 1}
            ]
        });
        t_arr.push({
            name: "Serum 207",
            unlocked: 15,
            exp: 50,
            materials: [
                {name: "Tarromin", count: 1},
                {name: "Ashes", count: 1}
            ]
        });
        t_arr.push({
            name: "Guthix rest tea",
            unlocked: 18,
            exp: 59.5,
            materials: [
                {name: "Guam leaf", count: 2},
                {name: "Harralander", count: 2},
                {name: "Marrentill", count: 2}
            ]
        });
        t_arr.push({
            name: "Restore potion",
            unlocked: 22,
            exp: 62.5,
            materials: [
                {name: "Harralander", count: 1},
                {name: "Red spiders' eggs", count: 1}
            ]
        });
        t_arr.push({
            name: "Blamish oil",
            unlocked: 25,
            exp: 80,
            materials: [
                {name: "Harralander", count: 1},
                {name: "Blamish snail slime", count: 1}
            ]
        });
        t_arr.push({
            name: "Energy potion",
            unlocked: 26,
            exp: 67.5,
            materials: [
                {name: "Harralander", count: 1},
                {name: "Chocolate dust", count: 1}
            ]
        });
        t_arr.push({
            name: "Defence potion",
            unlocked: 30,
            exp: 75,
            materials: [
                {name: "Ranarr weed", count: 1},
                {name: "Whiteberries", count: 1}
            ]
        });
        t_arr.push({
            name: "Agility potion",
            unlocked: 34,
            exp: 80,
            materials: [
                {name: "Toadflax", count: 1},
                {name: "Toad's legs", count: 1}
            ]
        });
        t_arr.push({
            name: "Combat potion",
            unlocked: 36,
            exp: 84,
            materials: [
                {name: "Harralander", count: 1},
                {name: "Goat horn dust", count: 1}
            ]
        });
        t_arr.push({
            name: "Prayer potion",
            unlocked: 38,
            exp: 87.5,
            materials: [
                {name: "Ranarr weed", count: 1},
                {name: "Snape weed", count: 1}
            ]
        });
        t_arr.push({
            name: "Super attack potion",
            unlocked: 45,
            exp: 100,
            materials: [
                {name: "Irit leaf", count: 1},
                {name: "Eye of newt", count: 1}
            ]
        });
        t_arr.push({
            name: "Superantipoison",
            unlocked: 48,
            exp: 106.3,
            materials: [
                {name: "Irit leaf", count: 1},
                {name: "Unicorn horn dust", count: 1}
            ]
        });
        t_arr.push({
            name: "Fishing potion",
            unlocked: 50,
            exp: 112.5,
            materials: [
                {name: "Avantoe", count: 1},
                {name: "Snape grass", count: 1}
            ]
        });
        t_arr.push({
            name: "Super energy potion",
            unlocked: 52,
            exp: 117.5,
            materials: [
                {name: "Avantoe", count: 1},
                {name: "Mort myre fungi", count: 1}
            ]
        });
        t_arr.push({
            name: "Super strength",
            unlocked: 55,
            exp: 125,
            materials: [
                {name: "Kwuarm", count: 1},
                {name: "Limpwurt root", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic essence potion",
            unlocked: 57,
            exp: 130,
            materials: [
                {name: "Starflower", count: 1},
                {name: "Gorak claw powder", count: 1}
            ]
        });
        t_arr.push({
            name: "Weapon poison",
            unlocked: 60,
            exp: 137.5,
            materials: [
                {name: "Kwuarm", count: 1},
                {name: "Dragon scale dust", count: 1}
            ]
        });
        t_arr.push({
            name: "Super restore",
            unlocked: 63,
            exp: 142.5,
            materials: [
                {name: "Snapdragon", count: 1},
                {name: "Red spiders' eggs", count: 1}
            ]
        });
        t_arr.push({
            name: "Super defence potion",
            unlocked: 66,
            exp: 150,
            materials: [
                {name: "Cadantine", count: 1},
                {name: "Whiteberries", count: 1}
            ]
        });
        t_arr.push({
            name: "Antidote+",
            unlocked: 68,
            exp: 155,
            materials: [
                {name: "Toadflax", count: 1},
                {name: "Coconut milk", count: 1},
                {name: "Yew roots", count: 1}
            ]
        });
        t_arr.push({
            name: "Anti-fire potion",
            unlocked: 69,
            exp: 157.5,
            materials: [
                {name: "Lantadyme", count: 1},
                {name: "Dragon scale dust", count: 1}
            ]
        });
        t_arr.push({
            name: "Ranging potion",
            unlocked: 72,
            exp: 162.5,
            materials: [
                {name: "Dwarf weed", count: 1},
                {name: "Wine of Zamorak", count: 1}
            ]
        });
        t_arr.push({
            name: "Weapon poison+",
            unlocked: 73,
            exp: 165,
            materials: [
                {name: "Coconut milk", count: 1},
                {name: "Red spiders' eggs", count: 1},
                {name: "Cactus spine", count: 1}
            ]
        });
        t_arr.push({
            name: "Magic potion",
            unlocked: 76,
            exp: 172.5,
            materials: [
                {name: "Lantadyme", count: 1},
                {name: "Potato cactus", count: 1}
            ]
        });
        t_arr.push({
            name: "Zamorak brew",
            unlocked: 78,
            exp: 175,
            materials: [
                {name: "Torstol", count: 1},
                {name: "Jangerberries", count: 1}
            ]
        });
        t_arr.push({
            name: "Antidote++",
            unlocked: 79,
            exp: 177.5,
            materials: [
                {name: "Coconut milk", count: 1},
                {name: "Irit leaf", count: 1},
                {name: "Magic roots", count: 1}
            ]
        });
        t_arr.push({
            name: "Saradomin brew",
            unlocked: 81,
            exp: 180,
            materials: [
                {name: "Toadflax", count: 1},
                {name: "Crushed bird's nest", count: 1}
            ]
        });
        t_arr.push({
            name: "Weapon poison++",
            unlocked: 82,
            exp: 190,
            materials: [
                {name: "Coconut milk", count: 1},
                {name: "Nightshade", count: 1},
                {name: "Poison ivy berries", count: 1}
            ]
        });
        return t_arr;
    }

    function generateHunterArray() {
        var t_arr = [];
        t_arr.push({
            name: "Crimson Swift",
            unlocked: 1,
            exp: 34,
            type: "Bird Snare"
        })
        t_arr.push({
            name: "Cerulean Twitch",
            unlocked: 11,
            exp: 64.5,
            type: "Bird Snare"
        })
        t_arr.push({
            name: "Tropical Wagtail",
            unlocked: 19,
            exp: 95.2,
            type: "Bird Snare"
        })
        t_arr.push({
            name: "Ferret",
            unlocked: 27,
            exp: 115.2,
            type: "Box Trap"
        })
        t_arr.push({
            name: "Prickly Kebbit",
            unlocked: 37,
            exp: 204,
            type: "Deadfall Trap"
        })
        t_arr.push({
            name: "Spotted Kebbit",
            unlocked: 43,
            exp: 104,
            type: "Falconry"
        })
        t_arr.push({
            name: "Grey Chinchompa",
            unlocked: 53,
            exp: 198.4,
            type: "Box Trap"
        })
        t_arr.push({
            name: "Red Salamander",
            unlocked: 59,
            exp: 272,
            type: "Net Trap"
        })
        t_arr.push({
            name: "Red Chinchompa",
            unlocked: 63,
            exp: 265,
            type: "Box Trap"
        })
        t_arr.push({
            name: "Imps",
            unlocked: 71,
            exp: 450,
            type: "Magic Box"
        })
        return t_arr;
    }

    function generateMagicArray() {
        var t_arr = [];

        t_arr.push({
            name: "Varrock Teleport",
            unlocked: 25,
            exp: 35,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Fire rune", count: 1},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Lumbridge Teleport",
            unlocked: 31,
            exp: 41,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Earth rune", count: 1},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Falador Teleport",
            unlocked: 37,
            exp: 48,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Water rune", count: 1},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Teleport to House",
            unlocked: 40,
            exp: 30,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Earth rune", count: 1},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Camelot Teleport",
            unlocked: 45,
            exp: 55.5,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Air rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Ardougne Teleport",
            unlocked: 51,
            exp: 61,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 2},
                {name: "Water rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Watchtower Teleport",
            unlocked: 58,
            exp: 68,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 2},
                {name: "Earth rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Trollheim Teleport",
            unlocked: 61,
            exp: 68,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 2},
                {name: "Fire rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Teleport to Ape Atoll",
            unlocked: 64,
            exp: 74,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 2},
                {name: "Fire rune", count: 2},
                {name: "Water rune", count: 2},
                {name: "Banana", count: 1}
            ]
        });
        t_arr.push({
            name: "Teleother Lumbridge",
            unlocked: 74,
            exp: 84,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Earth rune", count: 1},
                {name: "Soul rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Teleother Falador",
            unlocked: 82,
            exp: 92,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Water rune", count: 1},
                {name: "Soul rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Teleblock",
            unlocked: 85,
            exp: 80,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Death rune", count: 1},
                {name: "Chaos rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Teleother Camelot",
            unlocked: 90,
            exp: 100,
            type: "Teleport",
            materials: [
                {name: "Law rune", count: 1},
                {name: "Soul rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Wind Strike",
            unlocked: 1,
            exp: 5.5,
            type: "Combat",
            max_hit: 2,
            materials: [
                {name: "Mind rune", count: 1},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Water Strike",
            unlocked: 5,
            exp: 7.5,
            type: "Combat",
            max_hit: 4,
            materials: [
                {name: "Mind rune", count: 1},
                {name: "Water rune", count: 1},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Earth Strike",
            unlocked: 9,
            exp: 9.5,
            type: "Combat",
            max_hit: 6,
            materials: [
                {name: "Mind rune", count: 1},
                {name: "Earth rune", count: 2},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Fire Strike",
            unlocked: 13,
            exp: 11.5,
            type: "Combat",
            max_hit: 8,
            materials: [
                {name: "Mind rune", count: 1},
                {name: "Fire rune", count: 3},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Wind Bolt",
            unlocked: 17,
            exp: 13.5,
            type: "Combat",
            max_hit: 9,
            materials: [
                {name: "Chaos rune", count: 1},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Water Bolt",
            unlocked: 23,
            exp: 16.5,
            type: "Combat",
            max_hit: 10,
            materials: [
                {name: "Chaos rune", count: 1},
                {name: "Water rune", count: 2},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Earth Bolt",
            unlocked: 29,
            exp: 19.5,
            type: "Combat",
            max_hit: 11,
            materials: [
                {name: "Chaos rune", count: 1},
                {name: "Earth rune", count: 3},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Fire Bolt",
            unlocked: 35,
            exp: 21.5,
            type: "Combat",
            max_hit: 12,
            materials: [
                {name: "Chaos rune", count: 1},
                {name: "Fire rune", count: 4},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Crumble Undead",
            unlocked: 39,
            exp: 24.5,
            type: "Combat",
            max_hit: 15,
            materials: [
                {name: "Chaos rune", count: 1},
                {name: "Earth rune", count: 2},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Wind Blast",
            unlocked: 41,
            exp: 25.5,
            type: "Combat",
            max_hit: 13,
            materials: [
                {name: "Death rune", count: 1},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Water Blast",
            unlocked: 47,
            exp: 28.5,
            type: "Combat",
            max_hit: 14,
            materials: [
                {name: "Death rune", count: 1},
                {name: "Water rune", count: 3},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Iban Blast",
            unlocked: 50,
            exp: 30,
            type: "Combat",
            max_hit: 25,
            materials: [
                {name: "Death rune", count: 1},
                {name: "Fire rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Magic Dart",
            unlocked: 50,
            exp: 30,
            type: "Combat",
            max_hit: 19,
            materials: [
                {name: "Death rune", count: 1},
                {name: "Mind rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Smoke Rush",
            unlocked: 50,
            exp: 30,
            type: "Combat",
            max_hit: 14,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 2},
                {name: "Fire rune", count: 1},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Shadow Rush",
            unlocked: 52,
            exp: 31,
            type: "Combat",
            max_hit: 15,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 2},
                {name: "Soul rune", count: 1},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Earth Blast",
            unlocked: 53,
            exp: 31.5,
            type: "Combat",
            max_hit: 15,
            materials: [
                {name: "Death rune", count: 1},
                {name: "Earth rune", count: 4},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Blood Rush",
            unlocked: 56,
            exp: 33,
            type: "Combat",
            max_hit: 16,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 2},
                {name: "Blood rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Ice Rush",
            unlocked: 58,
            exp: 34,
            type: "Combat",
            max_hit: 17,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 2},
                {name: "Water rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Fire Blast",
            unlocked: 59,
            exp: 34.5,
            type: "Combat",
            max_hit: 16,
            materials: [
                {name: "Death rune", count: 1},
                {name: "Fire rune", count: 5},
                {name: "Air rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Saradomin Strike",
            unlocked: 60,
            exp: 35,
            type: "Combat",
            max_hit: 20,
            materials: [
                {name: "Blood rune", count: 2},
                {name: "Fire rune", count: 2},
                {name: "Air rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Claws of Guthix",
            unlocked: 60,
            exp: 35,
            type: "Combat",
            max_hit: 20,
            materials: [
                {name: "Blood rune", count: 2},
                {name: "Fire rune", count: 1},
                {name: "Air rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Flames of Zamorak",
            unlocked: 60,
            exp: 35,
            type: "Combat",
            max_hit: 20,
            materials: [
                {name: "Blood rune", count: 2},
                {name: "Fire rune", count: 4},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Smoke Burst",
            unlocked: 62,
            exp: 36,
            type: "Combat",
            max_hit: 18,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 4},
                {name: "Fire rune", count: 2},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Wind Wave",
            unlocked: 62,
            exp: 36,
            type: "Combat",
            max_hit: 17,
            materials: [
                {name: "Blood rune", count: 1},
                {name: "Air rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Shadow Burst",
            unlocked: 64,
            exp: 37,
            type: "Combat",
            max_hit: 19,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 4},
                {name: "Soul rune", count: 2},
                {name: "Air rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Water Wave",
            unlocked: 65,
            exp: 37.5,
            type: "Combat",
            max_hit: 18,
            materials: [
                {name: "Blood rune", count: 1},
                {name: "Water rune", count: 7},
                {name: "Air rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Blood Burst",
            unlocked: 68,
            exp: 39,
            type: "Combat",
            max_hit: 21,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 4},
                {name: "Blood rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Ice Burst",
            unlocked: 70,
            exp: 40,
            type: "Combat",
            max_hit: 22,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Chaos rune", count: 4},
                {name: "Water rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Earth Wave",
            unlocked: 70,
            exp: 40,
            type: "Combat",
            max_hit: 19,
            materials: [
                {name: "Blood rune", count: 1},
                {name: "Earth rune", count: 7},
                {name: "Air rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Smoke Blitz",
            unlocked: 74,
            exp: 42,
            type: "Combat",
            max_hit: 23,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Blood rune", count: 2},
                {name: "Fire rune", count: 2},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Fire Wave",
            unlocked: 75,
            exp: 42.5,
            type: "Combat",
            max_hit: 20,
            materials: [
                {name: "Blood rune", count: 1},
                {name: "Fire rune", count: 7},
                {name: "Air rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Shadow Blitz",
            unlocked: 76,
            exp: 43,
            type: "Combat",
            max_hit: 24,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Blood rune", count: 2},
                {name: "Soul rune", count: 2},
                {name: "Air rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Blood Blitz",
            unlocked: 80,
            exp: 45,
            type: "Combat",
            max_hit: 25,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Blood rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Ice Blitz",
            unlocked: 82,
            exp: 42,
            type: "Combat",
            max_hit: 26,
            materials: [
                {name: "Death rune", count: 2},
                {name: "Blood rune", count: 2},
                {name: "Water rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Smoke Barrage",
            unlocked: 86,
            exp: 48,
            type: "Combat",
            max_hit: 27,
            materials: [
                {name: "Death rune", count: 4},
                {name: "Blood rune", count: 2},
                {name: "Fire rune", count: 4},
                {name: "Air rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Shadow Barrage",
            unlocked: 88,
            exp: 49,
            type: "Combat",
            max_hit: 28,
            materials: [
                {name: "Death rune", count: 4},
                {name: "Blood rune", count: 2},
                {name: "Soul rune", count: 3},
                {name: "Air rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Blood Barrage",
            unlocked: 92,
            exp: 51,
            type: "Combat",
            max_hit: 29,
            materials: [
                {name: "Death rune", count: 4},
                {name: "Blood rune", count: 4},
                {name: "Soul rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Ice Barrage",
            unlocked: 94,
            exp: 52,
            type: "Combat",
            max_hit: 30,
            materials: [
                {name: "Death rune", count: 4},
                {name: "Blood rune", count: 2},
                {name: "Water rune", count: 6}
            ]
        });
        t_arr.push({
            name: "Confuse",
            unlocked: 3,
            exp: 13,
            type: "Curse",
            materials: [
                {name: "Body rune", count: 1},
                {name: "Earth rune", count: 2},
                {name: "Water rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Weaken",
            unlocked: 11,
            exp: 21,
            type: "Curse",
            materials: [
                {name: "Body rune", count: 1},
                {name: "Earth rune", count: 2},
                {name: "Water rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Curse",
            unlocked: 19,
            exp: 29,
            type: "Curse",
            materials: [
                {name: "Body rune", count: 1},
                {name: "Earth rune", count: 3},
                {name: "Water rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Bind",
            unlocked: 20,
            exp: 30,
            type: "Curse",
            materials: [
                {name: "Nature rune", count: 3},
                {name: "Earth rune", count: 3},
                {name: "Water rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Snare",
            unlocked: 50,
            exp: 60,
            type: "Curse",
            materials: [
                {name: "Nature rune", count: 3},
                {name: "Earth rune", count: 4},
                {name: "Water rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Vulnerability",
            unlocked: 66,
            exp: 76,
            type: "Curse",
            materials: [
                {name: "Soul rune", count: 1},
                {name: "Earth rune", count: 5},
                {name: "Water rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Enfeeble",
            unlocked: 73,
            exp: 83,
            type: "Curse",
            materials: [
                {name: "Soul rune", count: 1},
                {name: "Earth rune", count: 8},
                {name: "Water rune", count: 8}
            ]
        });
        t_arr.push({
            name: "Entangle",
            unlocked: 79,
            exp: 89,
            type: "Curse",
            materials: [
                {name: "Nature rune", count: 4},
                {name: "Earth rune", count: 5},
                {name: "Water rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Charge",
            unlocked: 80,
            exp: 180,
            type: "Curse",
            materials: [
                {name: "Blood rune", count: 3},
                {name: "Fire rune", count: 3},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Stun",
            unlocked: 80,
            exp: 90,
            type: "Curse",
            materials: [
                {name: "Soul rune", count: 1},
                {name: "Earth rune", count: 12},
                {name: "Water rune", count: 12}
            ]
        });
        t_arr.push({
            name: "Bones to Bananas",
            unlocked: 15,
            exp: 25,
            type: "Alchemy",
            materials: [
                {name: "Nature rune", count: 1},
                {name: "Earth rune", count: 2},
                {name: "Water rune", count: 2}
            ]
        });
        t_arr.push({
            name: "Low Level Alchemy",
            unlocked: 21,
            exp: 31,
            type: "Alchemy",
            materials: [
                {name: "Nature rune", count: 1},
                {name: "Fire rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Superheat Item",
            unlocked: 43,
            exp: 53,
            type: "Alchemy",
            materials: [
                {name: "Nature rune", count: 1},
                {name: "Fire rune", count: 4}
            ]
        });
        t_arr.push({
            name: "High Level Alchemy",
            unlocked: 55,
            exp: 65,
            type: "Alchemy",
            materials: [
                {name: "Nature rune", count: 1},
                {name: "Fire rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Bones to Peaches",
            unlocked: 60,
            exp: 35.5,
            type: "Alchemy",
            materials: [
                {name: "Nature rune", count: 1},
                {name: "Earth rune", count: 4},
                {name: "Water rune", count: 4}
            ]
        });
        t_arr.push({
            name: "Lvl-1 Enchant",
            unlocked: 7,
            exp: 17.5,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 1},
                {name: "Water rune", count: 1}
            ]
        });
        t_arr.push({
            name: "Lvl-2 Enchant",
            unlocked: 27,
            exp: 37,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 1},
                {name: "Air rune", count: 3}
            ]
        });
        t_arr.push({
            name: "Lvl-3 Enchant",
            unlocked: 49,
            exp: 59,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 1},
                {name: "Fire rune", count: 5}
            ]
        });
        t_arr.push({
            name: "Lvl-4 Enchant",
            unlocked: 57,
            exp: 67,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 1},
                {name: "Earth rune", count: 10}
            ]
        });
        t_arr.push({
            name: "Lvl-5 Enchant",
            unlocked: 68,
            exp: 78,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 1},
                {name: "Water rune", count: 15},
                {name: "Earth rune", count: 15}
            ]
        });
        t_arr.push({
            name: "Lvl-6 Enchant",
            unlocked: 87,
            exp: 97,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 1},
                {name: "Fire rune", count: 20},
                {name: "Earth rune", count: 20}
            ]
        });
        t_arr.push({
            name: "Charge Water Orb",
            unlocked: 56,
            exp: 66,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 3},
                {name: "Water rune", count: 30},
                {name: "Unpowered orb", count: 1}
            ]
        });
        t_arr.push({
            name: "Charge Earth Orb",
            unlocked: 60,
            exp: 70,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 3},
                {name: "Earth rune", count: 30},
                {name: "Unpowered orb", count: 1}
            ]
        });
        t_arr.push({
            name: "Charge Fire Orb",
            unlocked: 63,
            exp: 73,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 3},
                {name: "Fire rune", count: 30},
                {name: "Unpowered orb", count: 1}
            ]
        });
        t_arr.push({
            name: "Charge Air Orb",
            unlocked: 66,
            exp: 76,
            type: "Enchantment",
            materials: [
                {name: "Cosmic rune", count: 3},
                {name: "Air rune", count: 30},
                {name: "Unpowered orb", count: 1}
            ]
        });

        return t_arr;
    }

    function generateMiningArray() {
        var t_arr = [];

        t_arr.push({
            name: "Clay",
            unlocked: 1,
            exp: 5
        });
        t_arr.push({
            name: "Rune essence",
            unlocked: 1,
            exp: 5
        });
        t_arr.push({
            name: "Copper",
            unlocked: 1,
            exp: 17.5
        });
        t_arr.push({
            name: "Tin",
            unlocked: 1,
            exp: 17.5
        });
        t_arr.push({
            name: "Limestone",
            unlocked: 10,
            exp: 26.5
        });
        t_arr.push({
            name: "Blurite",
            unlocked: 10,
            exp: 17.5
        });
        t_arr.push({
            name: "Iron",
            unlocked: 15,
            exp: 35
        });
        t_arr.push({
            name: "Silver",
            unlocked: 20,
            exp: 40
        });
        t_arr.push({
            name: "Pure essence",
            unlocked: 30,
            exp: 5
        });
        t_arr.push({
            name: "Coal",
            unlocked: 30,
            exp: 50
        });
        t_arr.push({
            name: "Sandstone (30)",
            unlocked: 35,
            exp: 30
        });
        t_arr.push({
            name: "Sandstone (40)",
            unlocked: 35,
            exp: 40
        });
        t_arr.push({
            name: "Sandstone (50)",
            unlocked: 35,
            exp: 50
        });
        t_arr.push({
            name: "Sandstone (60)",
            unlocked: 35,
            exp: 60
        });
        t_arr.push({
            name: "Gold",
            unlocked: 40,
            exp: 65
        });
        t_arr.push({
            name: "Gem Rocks",
            unlocked: 40,
            exp: 65
        });
        t_arr.push({
            name: "Granite (50)",
            unlocked: 45,
            exp: 50
        });
        t_arr.push({
            name: "Granite (60)",
            unlocked: 45,
            exp: 60
        });
        t_arr.push({
            name: "Granite (75)",
            unlocked: 45,
            exp: 75
        });
        t_arr.push({
            name: "Mithril",
            unlocked: 55,
            exp: 80
        });
        t_arr.push({
            name: "Adamantite",
            unlocked: 70,
            exp: 95
        });
        t_arr.push({
            name: "Runite",
            unlocked: 85,
            exp: 125
        });

        return t_arr;
    }

    function generatePrayerArray() {
        var t_arr = [];

        t_arr.push({
            name: "Bones",
            unlocked: 1,
            exp: 4.5
        });
        t_arr.push({
            name: "Big/Jogre bones",
            unlocked: 1,
            exp: 15
        });
        t_arr.push({
            name: "Zogre bones",
            unlocked: 1,
            exp: 22.5
        });
        t_arr.push({
            name: "Babydragon bones",
            unlocked: 1,
            exp: 30
        });
        t_arr.push({
            name: "Wyvern bones",
            unlocked: 1,
            exp: 50
        });
        t_arr.push({
            name: "Dragon bones",
            unlocked: 1,
            exp: 72
        });
        t_arr.push({
            name: "Fayrg bones",
            unlocked: 1,
            exp: 84
        });
        t_arr.push({
            name: "Raurg bones",
            unlocked: 1,
            exp: 96
        });
        t_arr.push({
            name: "Dagannoth bones",
            unlocked: 1,
            exp: 125
        });
        t_arr.push({
            name: "Ourg bones",
            unlocked: 1,
            exp: 140
        });

        return t_arr;
    }

    function generateRunecraftingArray() {
        var t_arr = [];

        t_arr.push({
            name: "Air",
            unlocked: 1,
            exp: 5
        });
        t_arr.push({
            name: "Mind",
            unlocked: 2,
            exp: 5.5
        });
        t_arr.push({
            name: "Water",
            unlocked: 5,
            exp: 6
        });
        t_arr.push({
            name: "Mist",
            unlocked: 6,
            exp: 8
        });
        t_arr.push({
            name: "Earth",
            unlocked: 9,
            exp: 6.5
        });
        t_arr.push({
            name: "Dust",
            unlocked: 10,
            exp: 8.3
        });
        t_arr.push({
            name: "Mud",
            unlocked: 13,
            exp: 9.3
        });
        t_arr.push({
            name: "Fire",
            unlocked: 14,
            exp: 7
        });
        t_arr.push({
            name: "Smoke",
            unlocked: 15,
            exp: 8.5
        });
        t_arr.push({
            name: "Steam",
            unlocked: 19,
            exp: 9.3
        });
        t_arr.push({
            name: "Body",
            unlocked: 20,
            exp: 7.5
        });
        t_arr.push({
            name: "Lava",
            unlocked: 23,
            exp: 10
        });
        t_arr.push({
            name: "Cosmic",
            unlocked: 27,
            exp: 8
        });
        t_arr.push({
            name: "Chaos",
            unlocked: 35,
            exp: 8.5
        });
        t_arr.push({
            name: "Astral",
            unlocked: 40,
            exp: 8.7
        });
        t_arr.push({
            name: "Nature",
            unlocked: 44,
            exp: 9
        });
        t_arr.push({
            name: "Law",
            unlocked: 54,
            exp: 9.4
        });
        t_arr.push({
            name: "Death",
            unlocked: 65,
            exp: 10
        });

        return t_arr;
    }

    function generateSlayerArray() {
        var t_arr = [];

        t_arr.push({
            name: "Bat",
            level: 6,
            exp: 8,
            unlocked: 1
        });
        t_arr.push({
            name: "Black bear",
            level: 19,
            exp: 25,
            unlocked: 1
        });
        t_arr.push({
            name: "Grizzly bear",
            level: 21,
            exp: 27,
            unlocked: 1
        });
        t_arr.push({
            name: "Giant Bat",
            level: 27,
            exp: 32,
            unlocked: 1
        });
        t_arr.push({
            name: "Grizzly bear",
            level: 42,
            exp: 35,
            unlocked: 1
        });
        t_arr.push({
            name: "Ankou",
            level: 75,
            exp: 60,
            unlocked: 1
        });
        t_arr.push({
            name: "Aberrant spectre",
            level: 96,
            exp: 90,
            unlocked: 60
        });
        t_arr.push({
            name: "Abyssal demon",
            level: 124,
            exp: 150,
            unlocked: 85
        });

        return t_arr;
    }

    function generateSmithingArray() {
        var t_arr = [];

        t_arr.push({
            name: "Smelt Bronze",
            unlocked: 1,
            exp: 6.25,
            type: "Smelting",
            materials: [
                {name: "Copper ore", count: 1},
                {name: "Tin ore", count: 1}
            ]
        });
        t_arr.push({
            name: "Smelt Blurite",
            unlocked: 8,
            exp: 8,
            type: "Smelting",
            materials: [
                {name: "Blurite ore", count: 1}
            ]
        });
        t_arr.push({
            name: "Smelt Iron",
            unlocked: 15,
            exp: 12.5,
            type: "Smelting",
            materials: [
                {name: "Iron ore", count: 1}
            ]
        });
        t_arr.push({
            name: "Smelt Silver",
            unlocked: 20,
            exp: 13.67,
            type: "Smelting",
            materials: [
                {name: "Silver ore", count: 1}
            ]
        });
        t_arr.push({
            name: "Smelt Elemental",
            unlocked: 20,
            exp: 7.5,
            type: "Smelting",
            materials: [
                {name: "Elemental ore", count: 1},
                {name: "Coal", count: 4 }
            ]
        });
        t_arr.push({
            name: "Smelt Steel",
            unlocked: 30,
            exp: 17.5,
            type: "Smelting",
            materials: [
                {name: "Iron ore", count: 1},
                {name: "Coal", count: 2}
            ]
        });
        t_arr.push({
            name: "Smelt Gold",
            unlocked: 40,
            exp: 22.5,
            type: "Smelting",
            materials: [
                {name: "Gold ore", count: 1}
            ]
        });
        t_arr.push({
            name: "Smelt Gold (gauntlets)",
            unlocked: 40,
            exp: 56.2,
            type: "Smelting",
            materials: [
                {name: "Gold ore", count: 1}
            ]
        });
        t_arr.push({
            name: "Smelt Mithril",
            unlocked: 50,
            exp: 30,
            type: "Smelting",
            materials: [
                {name: "Mithril ore", count: 1},
                {name: "Coal", count: 4}
            ]
        });
        t_arr.push({
            name: "Smelt Adamantite",
            unlocked: 70,
            exp: 37.5,
            type: "Smelting",
            materials: [
                {name: "Adamantite ore", count: 1},
                {name: "Coal", count: 6}
            ]
        });
        t_arr.push({
            name: "Smelt Runite",
            unlocked: 85,
            exp: 50,
            type: "Smelting",
            materials: [
                {name: "Runite ore", count: 1},
                {name: "Coal", count: 8}
            ]
        });
        t_arr.push({
            name: "Smith Bronze",
            unlocked: 1,
            exp: 12.5,
            type: "Smelting",
            materials: [
                {name: "Bronze bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Smith Iron",
            unlocked: 15,
            exp: 25,
            type: "Smelting",
            materials: [
                {name: "Iron bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Smith Steel",
            unlocked: 30,
            exp: 37.5,
            type: "Smelting",
            materials: [
                {name: "Steel bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Smith Steel (cannonball)",
            unlocked: 30,
            exp: 25.6,
            type: "Smelting",
            materials: [
                {name: "Steel bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Smith Gold (helmet)",
            unlocked: 50,
            exp: 30,
            type: "Smelting",
            materials: [
                {name: "Gold bar", count: 3}
            ]
        });
        t_arr.push({
            name: "Smith Gold (bowl)",
            unlocked: 50,
            exp: 30,
            type: "Smelting",
            materials: [
                {name: "Gold bar", count: 2}
            ]
        });
        t_arr.push({
            name: "Smith Mithril",
            unlocked: 50,
            exp: 50,
            type: "Smelting",
            materials: [
                {name: "Mithril bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Smith Adamant",
            unlocked: 70,
            exp: 62.5,
            type: "Smelting",
            materials: [
                {name: "Adamantite bar", count: 1}
            ]
        });
        t_arr.push({
            name: "Smith Rune",
            unlocked: 85,
            exp: 75,
            type: "Smelting",
            materials: [
                {name: "Runite bar", count: 1}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Bronze",
            unlocked: 1,
            exp: 6.2+12.5,
            type: "Smelting",
            materials: [
                {name: "Copper ore", count: 1},
                {name: "Tin ore", count: 1}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Blurite",
            unlocked: 8,
            exp: 8+17.5,
            type: "Smelting",
            materials: [
                {name: "Blurite ore", count: 1}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Iron",
            unlocked: 15,
            exp: 12.5+25,
            type: "Smelting",
            materials: [
                {name: "Iron ore", count: 1}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Elemental",
            unlocked: 20,
            exp: 7.5+20,
            type: "Smelting",
            materials: [
                {name: "Elemental ore", count: 1},
                {name: "Coal", count: 4}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Elemental (mind)",
            unlocked: 20,
            exp: 7.5+30,
            type: "Smelting",
            materials: [
                {name: "Elemental ore", count: 1},
                {name: "Coal", count: 4}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Steel",
            unlocked: 30,
            exp: 17.5+37.5,
            type: "Smelting",
            materials: [
                {name: "Iron ore", count: 1},
                {name: "Coal", count: 2}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Steel (cannonball)",
            unlocked: 30,
            exp: 17.5+25.6,
            type: "Smelting",
            materials: [
                {name: "Iron ore", count: 1},
                {name: "Coal", count: 2}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Gold (gauntlets, helmet)",
            unlocked: 40,
            exp: 56.2+56.2+56.2+30,
            type: "Smelting",
            materials: [
                {name: "Gold ore", count: 3}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Gold (gauntlets, bowl)",
            unlocked: 40,
            exp: 56.2+56.2+30,
            type: "Smelting",
            materials: [
                {name: "Gold ore", count: 2}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Mithril",
            unlocked: 50,
            exp: 30+50,
            type: "Smelting",
            materials: [
                {name: "Mithril ore", count: 1},
                {name: "Coal", count: 4}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Adamantite",
            unlocked: 70,
            exp: 37.5+62.5,
            type: "Smelting",
            materials: [
                {name: "Adamantite ore", count: 1},
                {name: "Coal", count: 6}
            ]
        });
         t_arr.push({
            name: "Smelt+Smith Runite",
            unlocked: 85,
            exp: 50+75,
            type: "Smelting",
            materials: [
                {name: "Runite ore", count: 1},
                {name: "Coal", count: 8}
            ]
        });
        return t_arr;
    }

    function generateThievingArray() {
        var t_arr = [];
        t_arr.push({
            name: "Man/Woman",
            unlocked: 1,
            exp: 8,
            type: "pickpocket",
            loot: "3 coins"
        });
        t_arr.push({
            name: "Vegetable Stall",
            unlocked: 2,
            exp: 10,
            type: "stall",
            loot: "Onion, cabbage, potato, tomato, or garlic"
        });
        t_arr.push({
            name: "Baker's Stall",
            unlocked: 5,
            exp: 16,
            type: "stall",
            loot: "Cake, chocolate slice or bread"
        });
        t_arr.push({
            name: "Crafting Stall",
            unlocked: 5,
            exp: 16,
            type: "stall",
            loot: "    Chisel, ring mould, or necklace mould"
        });
        t_arr.push({
            name: "Monkey Food Stall",
            unlocked: 5,
            exp: 16,
            type: "stall",
            loot: "    Banana"
        });
        t_arr.push({
            name: "Monkey General Stall",
            unlocked: 5,
            exp: 16,
            type: "stall",
            loot: "Pot, hammer, or tinderbox"
        });
        t_arr.push({
            name: "Tea Stall",
            unlocked: 5,
            exp: 16,
            type: "stall",
            loot: "Onion, cabbage, potato, tomato, or garlic"
        });
        t_arr.push({
            name: "Farmer",
            unlocked: 10,
            exp: 14.5,
            type: "pickpocket",
            loot: "9 coins, 1 potato seed"
        });
        t_arr.push({
            name: "10 Coin Chest",
            unlocked: 13,
            exp: 7.8,
            type: "chest",
            loot: "10 coins"
        });
        t_arr.push({
            name: "Female H.A.M. member",
            unlocked: 15,
            exp: 18.5,
            type: "pickpocket",
            loot: "Buttons, rusty sword, damaged armour, feathers, bronze arrow, Clue Scroll (Easy), bronze axe, bronze dagger, bronze pickaxe, cow hide, iron axe, iron pickaxe, leather armour, logs, thread, raw anchovies, raw chicken, iron ore, coal, steel arrows, steel axe, steel pickaxe, grimy herbs, knife, needle, steel dagger, tinderbox, uncut jade, uncut opal, H.A.M. boots, H.A.M. gloves, H.A.M. cloak, H.A.M. shirt, H.A.M. robe, H.A.M. logo, H.A.M. hood, coins"
        });
        t_arr.push({
            name: "Male H.A.M. member",
            unlocked: 20,
            exp: 22.5,
            type: "pickpocket",
            loot: "    Buttons, rusty sword, damaged armour, feathers, bronze arrow, Clue Scroll (Easy), bronze axe, bronze dagger, bronze pickaxe, cow hide, iron axe, iron pickaxe, leather armour, logs, thread, raw anchovies, raw chicken, iron ore, coal, steel arrows, steel axe, steel pickaxe, grimy herbs, knife, needle, steel dagger, tinderbox, uncut jade, uncut opal, H.A.M. boots, H.A.M. gloves, H.A.M. cloak, H.A.M. shirt, H.A.M. robe, H.A.M. logo, H.A.M. hood, coins"
        });
        t_arr.push({
            name: "Silk Stall",
            unlocked: 20,
            exp: 24,
            type: "stall",
            loot: "Silk"
        });
        t_arr.push({
            name: "Wine Stall",
            unlocked: 22,
            exp: 27,
            type: "stall",
            loot: "Jug of water, jug of wine, grapes, empty jug, bottle of wine"
        });
        t_arr.push({
            name: "Warrior woman",
            unlocked: 25,
            exp: 26,
            type: "pickpocket",
            loot: "18 coins"
        });
        t_arr.push({
            name: "Al-Kharid warrior",
            unlocked: 25,
            exp: 26,
            type: "pickpocket",
            loot: "18 coins"
        });
        t_arr.push({
            name: "Seed Stall",
            unlocked: 27,
            exp: 10,
            type: "stall",
            loot: "Potato, onion, cabbage, tomato, sweetcorn, strawberry, watermelon, barley, hammerstone seed, asgarnian Seed, jute, yanillian seed, krandorian, wildblood, marigold, rosemary, nasturtium"
        });
        t_arr.push({
            name: "Nature Rune Chest",
            unlocked: 28,
            exp: 25,
            type: "chest",
            loot: "3 coins, Nature rune"
        });
        t_arr.push({
            name: "Rogue",
            unlocked: 32,
            exp: 35.5,
            type: "pickpocket",
            loot: "25/40 coins, lockpick, iron dagger(p), wine, 8 air runes."
        });
        t_arr.push({
            name: "Fur Stall",
            unlocked: 35,
            exp: 36,
            type: "stall",
            loot: "Grey wolf fur"
        });
        t_arr.push({
            name: "    Cave goblin",
            unlocked: 36,
            exp: 40,
            type: "pickpocket",
            loot: "Coins, iron ore, tinderbox, swamp tar, oil lantern, torch, green gloop soup, frogspawn gumbo, frog burger, crispy froglegs, bat shish, wall beast fingers, bullseye lantern, cave goblin wire . "
        });
        t_arr.push({
            name: "Master Farmer",
            unlocked: 38,
            exp: 43,
            type: "pickpocket",
            loot: "All allotment, hop, herb, bush and flower seeds, cactus seed, belladonna seed, mushroom spores."
        });
        t_arr.push({
            name: "Guard",
            unlocked: 40,
            exp: 46.8,
            type: "pickpocket",
            loot: "30 coins"
        });
        t_arr.push({
            name: "Fish Stall",
            unlocked: 42,
            exp: 42,
            type: "stall",
            loot: "Raw salmon, raw tuna, or raw lobster"
        });
        t_arr.push({
            name: "50 Coin Chest",
            unlocked: 43,
            exp: 125,
            type: "chest",
            loot: "50 coins"
        });
        t_arr.push({
            name: "Fremennik Citizen",
            unlocked: 45,
            exp: 65,
            type: "pickpocket",
            loot: "40 coins"
        });
        t_arr.push({
            name: "Bearded Pollnivnian Bandit",
            unlocked: 45,
            exp: 65,
            type: "pickpocket",
            loot: "40 coins"
        });
        t_arr.push({
            name: "Arrow Tip Chest",
            unlocked: 47,
            exp: 150,
            type: "chest",
            loot: "5 Steel Arrow Tips "
        });
        t_arr.push({
            name: "Crossbow Stall",
            unlocked: 49,
            exp: 52,
            type: "stall",
            loot: "Bronze bolts (3), bronze limbs, wooden stock"
        });
        t_arr.push({
            name: "Silver Stall",
            unlocked: 50,
            exp: 54,
            type: "stall",
            loot: "Silver ore"
        });
        t_arr.push({
            name: "Wall Safe",
            unlocked: 50,
            exp: 70,
            type: "minigame",
            loot: "20/40 coins, Uncut sapphire, Uncut emerald, Uncut ruby, Uncut diamond"
        });
        t_arr.push({
            name: "Desert Bandit",
            unlocked: 53,
            exp: 79.5,
            type: "pickpocket",
            loot: "30 coins, antipoison, lockpick"
        });
        t_arr.push({
            name: "Knight",
            unlocked: 55,
            exp: 84.3,
            type: "pickpocket",
            loot: "50 coins"
        });
        t_arr.push({
            name: "Pollnivian Bandit",
            unlocked: 55,
            exp: 84.3,
            type: "pickpocket",
            loot: "50 coins"
        });
        t_arr.push({
            name: "Blood Rune Chest",
            unlocked: 59,
            exp: 250,
            type: "chest",
            loot: "500 coins, 2 Blood runes"
        });
        t_arr.push({
            name: "Yanille Watchman",
            unlocked: 65,
            exp: 137.5,
            type: "pickpocket",
            loot: "60 coins, 1 bread"
        });
        t_arr.push({
            name: "Menaphite Thug",
            unlocked: 65,
            exp: 137.5,
            type: "pickpocket",
            loot: "60 coins"
        });
        t_arr.push({
            name: "Spice Stall",
            unlocked: 65,
            exp: 81,
            type: "stall",
            loot: "Spice"
        });
        t_arr.push({
            name: "Magic Stall",
            unlocked: 65,
            exp: 100,
            type: "stall",
            loot: "Air, earth, fire, water, or law rune"
        });
        t_arr.push({
            name: "Scimitar Stall",
            unlocked: 65,
            exp: 100,
            type: "stall",
            loot: "Iron scimitar"
        });
        t_arr.push({
            name: "    Paladin",
            unlocked: 70,
            exp: 151.75,
            type: "pickpocket",
            loot: "80 coins, 2 chaos runes"
        });
        t_arr.push({
            name: "King Lathas Chest",
            unlocked: 72,
            exp: 500,
            type: "chest",
            loot: "1,000 coins, Raw shark, Adamant ore, Uncut sapphire"
        });
        t_arr.push({
            name: "Gnome",
            unlocked: 75,
            exp: 198.5,
            type: "pickpocket",
            loot: "300 coins, 1 earth rune, gold ore, Fire orb, swamp toad, King worm"
        });
        t_arr.push({
            name: "Gem Stall",
            unlocked: 75,
            exp: 160,
            type: "stall",
            loot: "Uncut sapphire, uncut emerald, uncut ruby, uncut diamond"
        });
        t_arr.push({
            name: "Hero",
            unlocked: 80,
            exp: 275,
            type: "pickpocket",
            loot: "200/300 coins, 1 blood rune, 1 diamond, wine, 2 death runes, fire orb, gold ore"
        });
        t_arr.push({
            name: "Elf",
            unlocked: 85,
            exp: 353,
            type: "pickpocket",
            loot: "280/350 coins, 3 nature runes, diamond, wine, 2 death runes, fire orb, gold ore"
        });

        return t_arr;
    }

    function generateWoodcuttingArray() {
        var t_arr = [];

        t_arr.push({
            name: "Normal",
            unlocked: 1,
            exp: 25
        });
        t_arr.push({
            name: "Achey",
            unlocked: 1,
            exp: 25
        });
        t_arr.push({
            name: "Oak",
            unlocked: 15,
            exp: 37.5
        });
        t_arr.push({
            name: "Willow",
            unlocked: 30,
            exp: 67.5
        });
        t_arr.push({
            name: "Teak",
            unlocked: 35,
            exp: 85
        });
        t_arr.push({
            name: "Maple",
            unlocked: 45,
            exp: 100
        });
        t_arr.push({
            name: "Hollow",
            unlocked: 45,
            exp: 82.5
        });
        t_arr.push({
            name: "Mahogany",
            unlocked: 50,
            exp: 125
        });
        t_arr.push({
            name: "Arctic Pine",
            unlocked: 54,
            exp: 40
        });
        t_arr.push({
            name: "Yew",
            unlocked: 60,
            exp: 175
        });
        t_arr.push({
            name: "Magic",
            unlocked: 75,
            exp: 250
        });
        return t_arr;
    }
    updateCurrentLevel();
    document.getElementById("skill").addEventListener("change", function () {
      // Recalculate immediately so skill-specific options appear when relevant.
      calculateActions();
    });
</script>

**Edit 2026-12-07:** Support comma separators in XP values and rename page to new name
