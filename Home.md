### Get base table
`select event_date, event_timestamp, event_name from mytest.demo_table`

### The same but with formatted timestamp.
`
select
  FORMAT_TIMESTAMP("%Y-%m-%d %H:%M", TIMESTAMP_MICROS(event_timestamp)) as timestamp,
  event_name 
from mytest.demo_table
`



