### Get base table
`select event_date, event_timestamp, event_name from mytest.demo_table`

### The same but with timestamp parse.
`select event_date, TIMESTAMP_MICROS(event_timestamp) as timestamp, event_name 
from mytest.demo_table`



