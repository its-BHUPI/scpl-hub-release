<%*
// SCPL Hub - this small file only starts the hub. The hub itself is downloaded once, then keeps itself up to date.
const HUB_VERSION = "3.0.1";
// RELEASE NOTES: 3.0.1: opens faster, adds the Home page, and updates itself from now on.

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

const SOURCE = "https://raw.githubusercontent.com/its-BHUPI/scpl-hub-release/main";
const DIR = `${app.vault.configDir}/plugins/scpl-home/hub`, fs = app.vault.adapter;
try {
  let version = (await fs.exists(`${DIR}/current.txt`)) ? (await fs.read(`${DIR}/current.txt`)).trim() : "", first = null;
  if (!version || !(await fs.exists(`${DIR}/${version}/core.js`))) {
    new Notice("Setting up the SCPL Hub (needs internet, only this once)...", 6000);
    first = JSON.parse((await tp.obsidian.requestUrl({ url: `${SOURCE}/hub.json?t=${Date.now()}` })).text);
  }
  const start = first ? first.files["update.js"] : await fs.read(`${DIR}/${version}/update.js`);
  await new (Object.getPrototypeOf(async function () {}).constructor)("tp", "app", "Notice", "moment", "S", start)(tp, app, Notice, moment,
    { SOURCE, DIR, version, first, AUTO_UPDATE, PRESET_API_URL, PRESET_API_KEY, PRESET_CENTRES, DEFAULT_CENTRE, DATE_FMT });
} catch (e) {
  console.error("SCPL Hub", e); await fs.remove(`${DIR}/current.txt`).catch(() => {});      // the next run downloads the hub afresh
  new Notice("The SCPL Hub could not start: " + ((e && e.message) || e) + "\nCheck the internet and run it again.", 12000);
}
-%>
