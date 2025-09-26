// ProPredict - worker/adapters (examples)
// Files included in this single-file preview. Copy each part into its respective file under worker/adapters/

/* normalize.js */
function normalize({ source, home, away, date, markets }){
  return { source, timestamp: Date.now(), match: { home, away, date }, markets };
}
module.exports = { normalize };

/* forebet.js */
const axios = require('axios');
const cheerio = require('cheerio');
const { normalize: _normalize } = require('./normalize');

async function fetchForebet(match){
  const slug = match.toLowerCase().replace(/\s+/g, '-').replace(/[^a-z-ığüşöçİĞÜŞÖÇ0-9-]/g, '');
  const url = `https://www.forebet.com/en/football-predictions/${slug}`;
  const resp = await axios.get(url, { headers: { 'User-Agent': 'ProPredictBot/1.0' }, timeout: 10000 });
  const $ = cheerio.load(resp.data);
  const title = $('h1').first().text().trim();
  const home = title.split(' - ')[0] || match.split('-')[0].trim();
  const away = title.split(' - ')[1] || match.split('-')[1].trim();

  let homeP = parseFloat($('.home-win-prob').text()) || null;
  let drawP = parseFloat($('.draw-prob').text()) || null;
  let awayP = parseFloat($('.away-win-prob').text()) || null;

  if (!homeP || !drawP || !awayP){
    const probs = $('div.prediction-probs').text().replace(/%/g,'').match(/(\d+[\.,]?\d*)/g);
    if (probs && probs.length >=3){
      homeP = parseFloat(probs[0]); drawP = parseFloat(probs[1]); awayP = parseFloat(probs[2]);
    }
  }

  if (homeP != null && drawP != null && awayP != null){
    const total = homeP + drawP + awayP;
    homeP = homeP/total; drawP = drawP/total; awayP = awayP/total;
  } else {
    homeP = 0.45; drawP = 0.25; awayP = 0.30;
  }

  const markets = { '1x2': { home: homeP, draw: drawP, away: awayP }, over25: null, btts: null };
  return _normalize({ source: 'forebet', home, away, date: null, markets });
}
module.exports.fetchForebet = fetchForebet;

/* bettingexpert.js */
const axios_be = require('axios');
const cheerio_be = require('cheerio');
const { normalize: _normalize_be } = require('./normalize');

async function fetchBettingExpert(match){
  const slug = match.toLowerCase().replace(/\s+/g, '-').replace(/[^a-z0-9-]/g, '');
  const url = `https://www.bettingexpert.com/predictions/${slug}`;
  try{
    const resp = await axios_be.get(url, { headers: { 'User-Agent': 'ProPredictBot/1.0' }, timeout: 10000 });
    const $ = cheerio_be.load(resp.data);
    const header = $('h1').first().text().trim();
    const home = header.split(' - ')[0] || match.split('-')[0].trim();
    const away = header.split(' - ')[1] || match.split('-')[1].trim();

    let votesText = $('.prediction-bar').text().replace(/%/g,'');
    const probs = votesText.match(/(\d+[\.,]?\d*)/g);
    let homeP, drawP, awayP;
    if (probs && probs.length>=3){
      homeP = parseFloat(probs[0]); drawP = parseFloat(probs[1]); awayP = parseFloat(probs[2]);
    }

    if (homeP == null){ homeP = 0.4; drawP = 0.3; awayP = 0.3; }
    const total = homeP+drawP+awayP;
    const markets = { '1x2': { home: homeP/total, draw: drawP/total, away: awayP/total }, over25: null, btts: null };
    return _normalize_be({ source: 'bettingexpert', home, away, date: null, markets });
  } catch (err){
    return _normalize_be({ source: 'bettingexpert', home: match.split('-')[0].trim(), away: match.split('-')[1].trim(), date: null, markets: { '1x2': {home:0.45, draw:0.25, away:0.30}, over25:null, btts:null } });
  }
}
module.exports.fetchBettingExpert = fetchBettingExpert;

/* sofascore.js (puppeteer) */
const puppeteer = require('puppeteer');
const { normalize: _normalize_ss } = require('./normalize');

async function fetchSofaScore(matchUrlOrSlug){
  const url = matchUrlOrSlug.startsWith('http') ? matchUrlOrSlug : `https://www.sofascore.com/${matchUrlOrSlug}`;
  const browser = await puppeteer.launch({ args: ['--no-sandbox','--disable-setuid-sandbox'] });
  try{
    const page = await browser.newPage();
    await page.setUserAgent('ProPredictBot/1.0');
    await page.goto(url, { waitUntil: 'networkidle2', timeout: 30000 });
    const data = await page.evaluate(() => { return window.__SOFASCORE_INITIAL_STATE__ || window.__INITIAL_STATE__ || null; });

    if (!data){
      const title = await page.$eval('h1', el => el.innerText).catch(()=>null);
      const [home, away] = title ? title.split(' - ').map(s=>s.trim()) : (url.match(/([a-z-]+)-([a-z-]+)/i) || [null,'Home','Away']).slice(1);
      await browser.close();
      return _normalize_ss({ source: 'sofascore', home, away, date: null, markets: { '1x2': {home:0.45, draw:0.25, away:0.3}, over25:null, btts:null } });
    }

    const matchInfo = data.match || data.event || {};
    const home = matchInfo.home?.name || 'Home';
    const away = matchInfo.away?.name || 'Away';
    const markets = { '1x2': { home: null, draw: null, away: null }, over25: null, btts: null };
    await browser.close();
    return _normalize_ss({ source: 'sofascore', home, away, date: null, markets });
  } catch (err){
    await browser.close();
    throw err;
  }
}
module.exports.fetchSofaScore = fetchSofaScore;

/* flashscore.js (puppeteer) */
const { normalize: _normalize_fs } = require('./normalize');

async function fetchFlashscore(matchUrl){
  const browser = await puppeteer.launch({ args: ['--no-sandbox','--disable-setuid-sandbox'] });
  try{
    const page = await browser.newPage();
    await page.setUserAgent('ProPredictBot/1.0');
    await page.goto(matchUrl, { waitUntil: 'networkidle2', timeout: 30000 });
    const data = await page.evaluate(() => { return window.__INITIAL_STATE__ || null; });
    const title = await page.$eval('h1', el => el.innerText).catch(()=>null);
    const [home, away] = title ? title.split(' - ').map(s=>s.trim()) : ['Home','Away'];
    await browser.close();
    return _normalize_fs({ source: 'flashscore', home, away, date: null, markets: { '1x2': {home:0.45, draw:0.25, away:0.3}, over25:null, btts:null } });
  } catch (err){
    await browser.close();
    throw err;
  }
}
module.exports.fetchFlashscore = fetchFlashscore;

/* nowgoal.js */
const axios_ng = require('axios');
const cheerio_ng = require('cheerio');
const { normalize: _normalize_ng } = require('./normalize');

async function fetchNowGoal(match){
  const url = `https://www.nowgoal.com/search?keyword=${encodeURIComponent(match)}`;
  const resp = await axios_ng.get(url, { headers: { 'User-Agent': 'ProPredictBot/1.0' }, timeout: 10000 });
  const $ = cheerio_ng.load(resp.data);
  const item = $('.match-item').first();
  const home = item.find('.home').text().trim() || match.split('-')[0].trim();
  const away = item.find('.away').text().trim() || match.split('-')[1].trim();
  const markets = { '1x2': { home:0.45, draw:0.25, away:0.30 }, over25: null, btts: null };
  return _normalize_ng({ source: 'nowgoal', home, away, date: null, markets });
}
module.exports.fetchNowGoal = fetchNowGoal;

/* oddspedia.js */
const axios_op = require('axios');
const { normalize: _normalize_op } = require('./normalize');

async function fetchOddspedia(match){
  const searchUrl = `https://oddspedia.com/search?q=${encodeURIComponent(match)}`;
  try{
    const resp = await axios_op.get(searchUrl, { headers: { 'User-Agent': 'ProPredictBot/1.0' }, timeout: 10000 });
    if (resp.headers['content-type'] && resp.headers['content-type'].includes('application/json')){
      const body = resp.data;
      const ev = body.events && body.events[0];
      if (ev){
        const markets = { '1x2': { home: ev.odds.home, draw: ev.odds.draw, away: ev.odds.away }, over25: null, btts: null };
        return _normalize_op({ source: 'oddspedia', home: ev.home, away: ev.away, date: ev.start, markets });
      }
    }
  } catch (err){ /* fallback */ }
  const [home, away] = match.split('-').map(s=>s.trim());
  return _normalize_op({ source: 'oddspedia', home, away, date: null, markets: { '1x2': {home:0.45, draw:0.25, away:0.3}, over25:null, btts:null } });
}
module.exports.fetchOddspedia = fetchOddspedia;

/* adapters index */
module.exports.fetchFromSources = async function(match, sources){
  const results = [];
  if (sources.forebet) results.push(await module.exports.fetchForebet(match).catch(e=>({ source:'forebet', error: e.message })));
  if (sources.bettingexpert) results.push(await module.exports.fetchBettingExpert(match).catch(e=>({ source:'bettingexpert', error: e.message })));
  if (sources.sofascore) results.push(await module.exports.fetchSofaScore(match).catch(e=>({ source:'sofascore', error: e.message })));
  if (sources.flashscore) results.push(await module.exports.fetchFlashscore(match).catch(e=>({ source:'flashscore', error: e.message })));
  if (sources.nowgoal) results.push(await module.exports.fetchNowGoal(match).catch(e=>({ source:'nowgoal', error: e.message })));
  if (sources.oddspedia) results.push(await module.exports.fetchOddspedia(match).catch(e=>({ source:'oddspedia', error: e.message })));
  return results;
};

