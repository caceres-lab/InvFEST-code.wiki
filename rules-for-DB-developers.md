Just work in one table or procedure.

Protocol to follow. You see a issue that affect DB, so

1. Check if anybody is working on the table. 
2. IF NOBODY IS WORKING: you need to change the name issue to: [DBdev::table_name]...., set comment to working and set you as owner (People won't work on that table if the issue is open or will contact to you)
3. IF SOMEONE IS WORKING: contact to him/her and coordinate changes, only one person changing one table/or procedure
4. Any change should be apply to **dev database** while testing. First _DUMP from stable version to dev version_ the table or procedure you want to change if exists
5. When your change is working, apply the command that works to the **stable version** (IMPORTANT: TRY TO APPLY THE COMMAND/S WHEN POSSIBLE, AND AVOID TO COPY DATA DIRECTLY)
6. Close de ISSUE and comment the command used on the database or the change done.

### AUTOMATICALLY DONE
After each commit the DB will be dump and saved it following the next versioning system:

1. simple nomenclature a.b.c
2. a is only changed when there are major changes, important changes in structure, for instance, and entire table disappears [ONLY CHANGE THAT AFTER AGREEMENT WITH MAIN PERSON IN CHARGE]
3. b is changed when there are minor changes or significant fixes: something that was really wrong, like a calculation or showing something that shouldn't
4. c is changed when there are minor bugs: some text that is nor important, or not affect a lot to the user or information
