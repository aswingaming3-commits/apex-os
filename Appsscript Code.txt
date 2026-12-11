// APEX OS v7 — 2-Way Sync Bridge (Google Sheet APEX_STATE!A1 <-> Phone PWA)
// Paste into Extensions -> Apps Script in your Master Google Sheet,
// then click Deploy -> Manage deployments -> Edit (pencil) -> New version -> Deploy.
// Make sure "Who has access" is set to "Anyone".

const SHEET_NAME = 'APEX_STATE';

function getStateSheet_() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sh = ss.getSheetByName(SHEET_NAME);
  if (!sh) sh = ss.insertSheet(SHEET_NAME);
  return sh;
}

function doGet(e) {
  const sh = getStateSheet_();
  const raw = sh.getRange('A1').getValue() || '{}';
  return ContentService
    .createTextOutput(String(raw))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  try {
    const body = e && e.postData && e.postData.contents ? e.postData.contents : '';
    if (!body) throw new Error('Empty payload');
    const parsed = JSON.parse(body);
    if (!parsed.updatedAt) parsed.updatedAt = new Date().toISOString();
    const sh = getStateSheet_();
    sh.getRange('A1').setValue(JSON.stringify(parsed));
    return ContentService
      .createTextOutput(JSON.stringify({ ok: true, updatedAt: parsed.updatedAt }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: String(err) }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
