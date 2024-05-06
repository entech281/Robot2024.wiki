
# Programming
* user FMS and gozer from beginning of season!
* vision turret
* contribute ROI for photonvision
* clean up / complete entch libs ( move re-usable into there, especially logging )
* Robot self-reported cycle times, note statistics, time across field
  * use odometry to count field round trips, 
  * auto-record shots (how to know if they went in? )
* All subsystems should report errors (in logs as well as red LEDs) when they see something odd
   * shooter: battery voltage below 11v at any time during the shot
   * navx: no reading
* when odometry is no longer good or we lose pi, need to signal drivera
* pc script for competitions, that commits branch, deploys, and makes new branch. That way, each match is played with distinct commit
* Custom desktop network tables app.


# scouting
* add fast way to add tags vs comments in scout records. Ie, good defense vs comments.
* count the number of times a tag is applied, not just which ones. Should count tag botes in match scouting. 
* print and scan scouting, vs network app?
* streamlit bug; select box on mobile with large value count randomly doesnt get set
* move to nicegui? the form submitting debacle!
   * components are bi-directional, via on(event) and run_method(to component)
* refactor code to merge TBA data much better! 
* somehow pit scouting timestamps are not changing?
* scouting assignment and completion tracking page
* pull in TBA match predictions ( what endpoint is that? )
* pull in data from prior matches: https://www.thebluealliance.com/api/v3/team/frc281/event/2024gacmp/matches, but this is aggregated by alliance
* teach everyone how to use tags, so that notes and observations are captures
* download data for offline mode to use laptop without Internet 
* show tags counts/key things in alliance selection screen
