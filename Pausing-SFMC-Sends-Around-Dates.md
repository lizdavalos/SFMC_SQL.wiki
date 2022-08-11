# Pausing SFMC Sends around Dates

For single email journeys you can avoid sending on weekends using:
`WHERE DATENAME(weekday, GETDATE()) NOT IN ('Sunday','Saturday')`

To Skip holidays create a data extension with the dates to not send and use:
`WHERE GETDATE() NOT IN (SELECT HolidayDate FROM Holidays)`

Limit a branch of a journey (in this case tied to a specific campaign) to only sending in an adjustable date range, create a data extension with start and end dates for sending:

`LEFT JOIN JourneySchedule s
ON m.campaignid = s.campaignid`

`WHERE getdate() >= s.startdate
AND getdate() < s.enddate 
AND CampaignID = 'MY JOURNEY NAME')`