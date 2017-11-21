## Auto Dir
isAutoDir is boolean.  
isAutoDir is maintained by object program.  
When user clicks button, program toggles isAutoDir, and publishes "changedirection-complete".  

Two objects subscribe to changedirection-complete: coach and desk.  
When isAutoDir is true, 
  