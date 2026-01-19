# Fuel-Price
analyzing fuel price trends and their causes, WIP 
select
date,
value,
((value - previous_value) / nullif(previous_value, 0)) * 100 as percent_change
from
(
select 
date,
value,
lag(value) over (order by Date) as previous_value
from fuel_price
where date > '2014-11-02' ) t;
