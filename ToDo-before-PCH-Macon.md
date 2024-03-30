# To do before PCH Macon

## Priorities
### Competition bot
1. slow transfer relative to intake to prevent extending the note? keep the note ROUND
2. Set podium speed/angle
4. try out active/continuous arm/shooter shooting
5. ~document shooting control options,~ **[DONE]** 
6. ~add extra vision camera ( if doing #1 above) ( angle them up a bit?)~ **[DONE]**
7. ~up/down arm profiles + arm speed~ **[DONE]**
8. ~LED lights indicating ready to shoot~ **[CANCEL]**
8. ~Haptic feedback to driver indicating ready to shoot~ **[DONE]**

### Practice bot
1. ~Increase robot drive speed~ **[DONE]**
5. ~why can we not move sideways when touching the wall?~ **[DONE]**
6. Verify any link between max speed and slew rate limiting
8. 3 piece auto with shot from initial position

## Robot
* ~separate motion profiles for up and down~ **[DONE]**
* 100% accurate, fast shot from TOUCHING podium
* ~Move faster-- could move as much as 25% faster~ **[DONE]** 
* ~Verify that robot gets stuck when pressed against wall and fix~ **[DONE]**
* Shoot faster. Our time to shoot from shooting position: 3-4 sec. Other robots: < 1s
* consider shoot-on-the move?
* reliable 3 piece auto
   * shoot first note without moving 
   * configurable initial delay to avoid note collisions with partners
* more reliable amp shooting ( our accuracy, about 66% )
   * sensor alignment helpful? 
* ~try adding other side camera on existing PI~ **[DONE]**
* ~haptic feedback ( rumble) for when we have a note~ **[DONE]**
* operator camera showing note situation for operator?


## Scouting
* simplify to only amp miss/attempt, touching subwoofer miss/attempt, other miss/attempt
* epa vs teleop points graph