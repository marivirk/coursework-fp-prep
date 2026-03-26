# personal prepwork for final project
## manually imported from a previous forced-private repo (school account)
  
final project for group of 4 required the use of socket.io, node.js in order to create a system with real-time updates between 7 different ui-s - 3 interactive and 4 displays.  

as a complete novice i embarked on a mission to learn by creating a sort of prototype and adding new functionality layer-by-layer, in the hopes that that would better emphasise differences between possible approaches, and the full scope of changes each new addition brings.  
(this is why my code is disgustingly over-commented - im taking study notes)  

decided to try using React for visuals (with vite v 5, as an old-laptop-user)  

have not yet created a dual-run script so for now its:  

Prod-build, 10min timer:  
- server  
`npm start`  
- client at port: 5173   
`npm run build`  
  
Dev-build, 1min timer:
- server  
`npm run server-dev`  
- client at port 5173  
`npm run dev` 


due to the manual import i lost the commit-history but:  
* first created a timestamp-based timer  
* then turned it into a heartbeat-style timer  
* added stopper functionality with single control button  
* added two stopper-buttons to imitate certain final-project requirements  
* added a visual leaderboard component  
* first steps to begin demolishing current structure and move towards a proper state-based system  
* -> imported after this step and started new branch <-