sqlcmd -S . -v CENTRALDBFOLDER="C:\CentralDB\TEST" -i CentralDB_DDL.sql -y 40 -Y 40

C:\Users\hliang\Documents\GitHub\CentralDB>sqlcmd -S . -v CENTRALDBFOLDER="C:\CentralDB\TEST" -i CentralDB_DDL.sql -y 40 -Y 40
#
# Usage Example :
#       sqlcmd -S . -v CENTRALDBFOLDER="C:\CentralDB" -i CentralDB_DDL.sql -y 40 -Y 40
#
Changed database context to 'master'.
Changed database context to 'CentralDB'.
Changed database context to 'master'.
Changed database context to 'msdb'.
Changed database context to 'msdb'.
Changed database context to 'msdb'.
Changed database context to 'msdb'.
#
# Quick validation for Central DB (32 table count) and jobs (4 jobs)
#
Changed database context to 'CentralDB'.
Central_Table_Count
-------------------
                 32

(1 rows affected)
name                                     enabled description                              date_created
---------------------------------------- ------- ---------------------------------------- -----------------------
CentralDB: SQL Server Inventory                1 http://github.com/hyliangca/CentralDB    2022-03-24 14:57:59.990
CentralDB: Baseline Stats                      1 http://github.com/hyliangca/CentralDB    2022-03-24 14:57:59.910
CentralDB: Server Ping Status                  1 http://github.com/hyliangca/CentralDB    2022-03-24 14:57:59.953
CentralDB: Wait Stats                          1 http://github.com/hyliangca/CentralDB    2022-03-24 14:58:00.027

(4 rows affected)
JobName                                  StepNo      StepName                                 StepType                                 ExecutableCommand
---------------------------------------- ----------- ---------------------------------------- ---------------------------------------- ----------------------------------------
CentralDB: Baseline Stats                          1 Collect Baseline Stats                   PowerShell                               C:\CentralDB\TEST\BaselineStats.ps1
CentralDB: Server Ping Status                      1 Ping all Servers in CentralDB            PowerShell                               C:\CentralDB\TEST\SQLPing.ps1
CentralDB: SQL Server Inventory                    1 SQL Server Inventory                     PowerShell                               C:\CentralDB\TEST\CentralInventory.ps1
CentralDB: Wait Stats                              1 Collect Wait Stats                       PowerShell                               C:\CentralDB\TEST\WaitStats.ps1

(4 rows affected)

C:\Users\hliang\Documents\GitHub\CentralDB>