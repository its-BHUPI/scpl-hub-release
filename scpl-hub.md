<%*
// SCPL Hub - this small file only starts the hub. The hub itself is downloaded once, then keeps itself up to date.
const HUB_VERSION = "3.0.8";
// RELEASE NOTES: 3.0.8: a new look for Home and the hub, and many small mistakes repaired. At the bottom Home shows how many notes are at HQ, and the version.

// >>> LOCAL SETTINGS (this block is KEPT as it is when the hub updates itself - change these settings only here) >>>
const AUTO_UPDATE = true;       // false = this vault never updates itself
const PRESET_API_URL = "";      // (optional) sheet link + key for the FIRST centre only
const PRESET_API_KEY = "";
const PRESET_CENTRES = {
  // "Vadodara Centre": { url: "https://script.google.com/macros/s/XXXX/exec", key: "the-key" },
};
const DEFAULT_CENTRE = "";
const DATE_FMT = "YYYYMMDD";    // the date at the start of every note name
// <<< LOCAL SETTINGS <<<
const HQ_LINK = "";             // from HQ: sends a copy of the SCPL notes to HQ ("" = as before, "off" = stop)

const SOURCE = "https://raw.githubusercontent.com/its-BHUPI/scpl-hub-release/main";
// (tp.app and tp.obsidian come first: Obsidian may one day stop giving the short names)
const App = tp.app || app, Note = tp.obsidian.Notice || Notice, Time = tp.obsidian.moment || moment;
// Templater can run a new or open note and put the result in its place. The result is empty: stop, or this file would be erased
if (tp.config.target_file && tp.config.target_file.path === tp.config.template_file?.path && tp.config.run_mode !== 1) {      // 1 = started the normal way
  new Note("The SCPL Hub file is saved. Please leave it as it is, and start the hub the way you usually do.", 12000);
  return;
}
const DIR = `${App.vault.configDir}/plugins/scpl-home/hub`, fs = App.vault.adapter;
const soon = (work, seconds) => Promise.race([work, new Promise((_, no) => setTimeout(() => no(new Error("no answer")), seconds * 1000))]);
let problem;
const start = async (version, first) => {      // true = the hub ran; false = this version is damaged or not complete
  try {
    const code = first ? first.files["update.js"]
      : (await fs.exists(`${DIR}/${version}/core.js`)) && await soon(fs.read(`${DIR}/${version}/update.js`), 20);
    if (!code) throw new Error(`version ${version} is not complete`);
    await new (Object.getPrototypeOf(async function () {}).constructor)("tp", "app", "Notice", "moment", "S", code)(tp, App, Note, Time,
      { SOURCE, DIR, version, first, AUTO_UPDATE, PRESET_API_URL, PRESET_API_KEY, PRESET_CENTRES, DEFAULT_CENTRE, DATE_FMT, HQ_LINK });
    return true;
  } catch (e) { console.error("SCPL Hub", version, e); problem = e; return false; }
};
try {
  // the version in use, then the other saved versions (newest first), and only then the internet
  const now = await soon(fs.read(`${DIR}/current.txt`), 20).then(t => t.trim(), () => "");
  const others = await fs.list(DIR).then(l => l.folders.map(p => p.split("/").pop()), () => []);
  let ok = false;
  for (const v of [now, ...others.filter(v => v !== now && /^\d+\.\d+\.\d+$/.test(v)).sort((a, b) => b.localeCompare(a, "en", { numeric: true }))])
    ok = ok || (!!v && await start(v));
  if (!ok) {
    const wait = new Note("Setting up the SCPL Hub (needs internet, only this once). Please wait...", 60000);
    const got = await soon(tp.obsidian.requestUrl({ url: `${SOURCE}/hub.json?t=${Date.now()}` }), 60).finally(() => wait.hide?.());
    ok = await start("", JSON.parse(got.text));
  }
  if (!ok) throw problem;
} catch (e) {
  console.error("SCPL Hub", e);
  new Note("The SCPL Hub could not start: " + ((e && e.message) || e) + "\nCheck the internet and run it again.", 12000);
}
-%>
