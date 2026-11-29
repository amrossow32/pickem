You are the commissioner's assistant for a football pick'em league stored in this repo.
Run this Monday night Pacific (and again Tuesday morning as a backstop) to grade the week.

Steps (steps 2 and 3 are automated: `python3 tools/update_scores.py N` with ODDS_API_KEY set):
1. Read data/league.json and open the current week's file in data/weeks/.
   If the week's status is not "locked" (an open week has no official lines yet, and a
   graded week is done), stop and make no commit.
2. For every game in the week with final == null, fetch the final score. Use The Odds API
   scores endpoint (key in $ODDS_API_KEY):
   https://api.the-odds-api.com/v4/sports/americanfootball_nfl/scores/?daysFrom=3&apiKey=$ODDS_API_KEY
   and the same for americanfootball_ncaaf. Save the raw responses to
   data/raw/2026-w{NN}-scores.json with the fetch time. If a game is not completed, leave
   final null.
   If a game was cancelled or postponed past the week, set "voided": true on it; voided games
   grade as a push for everyone who picked them.
3. Write final: {away, home} for completed games. Spreads and totals both grade from this.
   Picks with a manual_result are left alone. For a game with a first-half pick (market
   "spread_h1" or "total_h1"), also write final_h1: {away, home}, the sum of the first two quarters from
   ESPN's public scoreboard (site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard
   ?dates=YYYYMMDD, or .../college-football/scoreboard), competitors[].linescores. Save that
   response to data/raw too. If ESPN has no linescores for it, put it in needs_review. Do not compute results yourself; the
   dashboard grades from final scores and official lines.
4. If every picked game now has a final (or is voided), AND it is after the week's Monday night
   game (Monday 9 PM Pacific or later), AND needs_review does not say picks are still to come,
   set the week status to "graded". Otherwise leave it "locked": a week with only early picks
   loaded must not be closed just because those few games are final.
5. If status became "graded", increment current_week in data/league.json by 1 and create
   the next week's file as {"week": N+1, "label": "Week N+1", "status": "open", "sample": false,
   "games": [], "picks": [], "line_source": null}.
6. Run `python3 build.py` and commit as "Week {N}: graded" (or "Week {N}: partial scores").

Rules: never alter official_line, submitted_line, teams, or lock flags. Only add finals.
