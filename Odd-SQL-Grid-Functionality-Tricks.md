The NLS SQL Grid is useful for anyone who doesn't know how to write an SQL statement, like a normal floor manager, but is very limited in comparison to writing an actual SQL statement. This page is for any interesting quirks people may find that will help expand on the grid's use.

## Tables
### loanacct

#### Unlisted Fields

* loan_group_no - Enables campaigns by loan group rather than portfolio

## Criteria

* = Today will not work, but >= or <= Today, and < Today+1 works
  * To get Today, use 2 fields with criteria: < Today+1 and > Today-1