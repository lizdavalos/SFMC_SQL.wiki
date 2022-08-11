# Pausing SFMC Sends around Dates

For single email journeys you can avoid sending on weekends using:
`WHERE DATENAME(weekday, GETDATE()) NOT IN ('Sunday','Saturday')`

To Skip holidays create a data extension with the dates to not send and use:
`WHERE GETDATE() NOT IN (SELECT HolidayDate FROM Holidays)`

Limit a branch of a journey to only sending in an adjustable date range, create a data extension with the journey name, start date for sending and end date for sending)

`WHERE GETDATE() IN (SELECT HolidayDate FROM Holidays AND JourneyName = 'MY JOURNEY NAME')`