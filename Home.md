Welcome to the DailyActivitiesOrganizer wiki!

# General ideas  
one block is an activity i.e. reading, training, learning, clean the desk 5 min and so on  
randomly showing the blocks?  
cli note a block ready for the day or how many minutes done so far  
ordinary order for the blocks  
weekly plan for activities that not are on daily basis (every other day (or third and so on), mondays and thursdays)  
every block has an estimated time  
logging of status for the blocks at the end of the day (to a file)  
mail sent during the day for blocks which are not done yet (scheduled time or random time or random in time frame), perhaps more than one mail per day?  
perhaps notifications for ubuntu (not neccesary)  
change order of blocks as priorities change  
discharg this days block if it is not relevant or the time flies (a note in the logg that it was on purpose, not just didn't get the time. Could be valuable information)  
mail function is a deamon running in the background?  
perhaps a weekly mail of status.  
logging includes time marked as done  
perhaps preferred time for block [i.e. 19:30-20:00]  
add block for just today  
the background function is used with a argument and scheduled in cron every hour? If wanted: add hours ok to email at random time. Used for reloading activity list the next day, send mail of remaining activities  
list of dictionaries: id (sorted order, (0 = done: don't show)?), name, time planned, time spent, order (0 = random), periodicity (if that is a word) (0 = fixed weekdays), weekday(s) [check day of week, use numbers] (only used if periodicity is 0), current value of "day counter" (day 2 of 3, no activity today but tomorrow)

file format: JSON
files: log file (date of day, blocks done with time stamp. At the end of the day logg not completed blocks), block file (wiht name of the block, estimated time consumption, order (or ok to put randomly after those with order), perhaps preferred time frame)  

example of how i think the cli will work.  
scriptname.py mindfulness done  [mark mindfulness as done for the day] [mindfulness is a blockname]

scriptname.py mindfulness 15  [mark mindfulness as 15 minutes done] if time is greater than estimated time note in logg and mark as done

scriptname.py --list [show blocks left today]

scriptname.py --today [show all blocks, those done will be marked as done, those with time left will show both time done and time left]

#scriptname.py --order {blockname} 1 [set blockname as first today, change those beneath. will only affect todays order]  
#scriptname.py --order {blockname} random [set blockname as random after those with fixed positions today, will only affect todays order]

#scriptname.py --settings [print block file information and how to change the file] Or perhaps change the file

scriptname.py --check [check block file is ok (no double ordered blocks and so on)]

#scriptname.py --reload [loads block file again to get newly added blocks]

scriptname.py --shuffle [rerun random order if any blocks have random order]

scriptname.py --add {blockname} {order/"random"} [add a block for just today together with order or random]  

scriptname.py --background {start time, stop time} [for random email send time] time: only hours?

#the block file contains a header with information on how to change the file manually (which is the only way?)

change time (today, block)  
remove from block  
store to block  
change order (block)  
change weekdays (block)  
change periodicity (block)  

# Progress of work
## To do [will be populated as work continues, not too many at a time]
clean out debug and print lines not needed    
fine tune print statements  
check std_err messages?  
more help texts?    
try except for input?   
check block change order: possible to exit with same order?

## Work in progress      


check location for files in different OS (pathlib, Path?)

## Done
Github   
start python file  
begin argparse part  
check man page info  
start wiki info?  
check where (if) github stores files locally (asked at the pybites slack git channel). It doesn't, you need to clone the repository to get it locally.   
sort function
test argparse  First only display, then do the actual work... 
show help (usage)   
create data structure  
get current time and date (for logging in file)  
plan which file to use (block.txt, today.txt, log.txt?)
contents of the files  
write to and load file     
Get Periodicity, Weekdays and Day_counter into action  
rerun shuffle    
read email properties (json)  
mail function    
check which properties is needed for sending email  
add short and long arguments for each command      
add block    
delete block      
change order for block      
change periodicity/weekday for block  
check crontab file structure modification?    
change planned time for block      
add periodicity / weekdays for add activity to block (modify addActivity for use with today, pass 0:s ?)      
file debug.do in config folder is the flag for adding debug info in debug.txt (no debug.do file: no entries added)  
activities from block.json disapers? write to block instead of today somewhere??  
got periodicity to work again  
