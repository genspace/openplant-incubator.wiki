```
library(DBI)
library(odbc)

con <- dbConnect(
  odbc::odbc(),
  .connection_string = "{str}")

exp <- data.frame(expId = 1, plantId = 1)

metrics <- data.frame(
  date = NA, plantId = 1, imgRaw = NA, 
  imgPcd = NA, imgFinal = NA, size = NA, health = NA
)

sensors <- data.frame(
  date = NA, temp = 1, light = NA, humidity = NA
)

DBI::dbListTables(con)

dbCreateTable(con, "experiments", exp)
dbCreateTable(con, "imageMetrics", metrics)
dbCreateTable(con, "sensorsReadings", sensors)
```