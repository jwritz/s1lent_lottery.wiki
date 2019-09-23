## [v1.0.4](https://github.com/jwritz/s1lent_lottery/releases/tag/v1.0.4) Pool Lottery (_latest_)
* Added Pool Prize option to `prize` in lottery config. This allows the prize values to dynamically change based on purchases made by players (configurable percent of ticket price)
  * SQL:
    * Added `pool` column to lottery_drawings
    * Created v1.0.4 update .sql
* Added print statements to server for displaying when drawings are drawn and time between drawings (wait time)
## [v1.0.3](https://github.com/jwritz/s1lent_lottery/releases/tag/v1.0.3) Graphics Update
* Added lottoTicket image
* Adjusted colors throughout to match image
### __*IMPORTANT If updating from v1.0.1 or earlier, please read [v1.0.2 change log](https://github.com/jwritz/s1lent_lottery/releases/tag/v1.0.2)*__
## [v1.0.2](https://github.com/jwritz/s1lent_lottery/releases/tag/v1.0.2) My Tickets
* Added My Tickets menu to display player's tickets with ticket info (draw time/date, prize(if drawn), picked numbers)
  * Changed .sql for lottery_tickets to include date and time of drawing
  * **IMPORTANT** If updating from a previous version, import `s1lent_lottery/updates/s1lent_lottery_update)v1.0.2.sql` into your database. See [Updating Database](https://github.com/jwritz/s1lent_lottery/wiki/Updating)
* Added prize display on ticket purchase menu (hover over button to display values), displays prize for each X number of matches
* Added different notification if players try to redeem tickets when they do not have any tickets available to be redeemed
* *Remember when updating, config changes need to be transferred to new version*

## [v1.0.1](https://github.com/jwritz/s1lent_lottery/releases/tag/v1.0.1)
* Added additional error checking for the database. Ensures that each drawing is initially created.
* Added error codes to errors (<>)

## [v1.0.0](https://github.com/jwritz/s1lent_lottery/releases/tag/v1.0.0)
* Initial Release