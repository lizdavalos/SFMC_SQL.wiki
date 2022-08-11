This automation is designed to stored all email sends and engagement in data extensions, update keys for converted leads so a full send history exists for contact in SFMC, store system and imported unsubscribes and bounced for use in suppression from entering journey or identifying journey exits.

* The automation includes 5 steps, each step has an explanation of what it does.
* There are 8 data extensions related to this automation, staging data extensions are used to ensure imported data is maintained.

[Link to the package](https://drive.google.com/file/d/1-k-PzCM64EsxtBntjrw48HDVIaiyufnL/view?usp=sharing).

Email Engagement Query:
`SELECT`
`y.SubscriberKey,`
`y.eventdate as SentDate,`
`y.EmailName,`
`y.jobid,`
`y.JourneyName,`
`COALESCE(y.opendate,y.clickdate) AS 'opendate',`
`y.clickdate`

`FROM`
`(SELECT`
`s.SubscriberKey,`
`MAX(s.eventdate) as eventdate,`
`LEFT(COALESCE(j.EmailName,ja.activityname),150) AS EmailName,`
`s.jobid,`
`COALESCE(LEFT(jy.JourneyName,150),'Nonjourney send') as JourneyName,`
`(SELECT MIN(o.eventdate) AS 'opendate' `
    `FROM _Open o `
    `WHERE s.subscriberkey = o.subscriberkey `
    `AND s.jobid = o.jobid `
    `AND o.eventdate >= DATEADD(d,-2,GETDATE())`
    `GROUP BY o.subscriberkey, o.jobid) AS 'opendate',`
`(SELECT MIN(c.eventdate) AS 'clickdate' `
    `FROM _click c `
    `WHERE s.subscriberkey = c.subscriberkey `
    `AND s.jobid = c.jobid `
    `AND c.eventdate >= DATEADD(d,-2,GETDATE())`
    `GROUP BY c.subscriberkey,c.jobid) AS 'clickdate'`
`FROM _Sent s`

`LEFT JOIN _Job j`
`ON s.jobid = j.jobid`

`left join [_JourneyActivity] ja `
`on s.TriggererSendDefinitionObjectID = ja.JourneyActivityObjectID`

`left join [_Journey] jy`
`on ja.VersionID = jy.VersionID`

`WHERE s.eventdate >= DATEADD(d,-60,GETDATE())`
`AND s.subscriberKEy IS NOT NULL`
`AND s.jobid is not null`

`GROUP BY `
`s.SubscriberKey,`
`COALESCE(j.EmailName,ja.activityname),`
`s.jobid,`
`jy.JourneyName`
`) y`
`WHERE (y.opendate IS NOT NULL`
`OR y.clickdate IS NOT NULL)`
`AND CONCAT(y.SubscriberKey,y.jobid,y.eventdate) NOT IN (SELECT CONCAT(z.SubscriberKey,z.jobid,z.sentdate) FROM EmailEngagement z)`

All unsubscribed query, including union of AutoSuppression list import for previous unsubscribes:
`SELECT`
`x.SubscriberKey,`
`x.EmailAddress,`
`x.UnsubscribedDate,`
`x.Source,`
`x.DateAdded`
`FROM`
`(`
`SELECT`
`z.SubscriberKey,`
`z.EmailAddress,`
`MAX(z.UnsubscribedDate) as UnsubscribedDate,`
`z.Source,`
`MIN(z.DateAdded) as DateAdded,`
`row_number() over (partition by z.emailaddress order by HasSubKey desc) AS ranking`
`FROM`
`( `
`SELECT`
`CASE WHEN u.subscriberkey LIKE '%@%' THEN 0 ELSE 1 END as HasSubKey,`
`u.SubscriberKey,`
`u.EmailAddress,`
`u.UnsubscribedDate,`
`u.Source,`
`u.DateAdded`
`FROM Unsubscribed_Staging u`

`UNION`

`SELECT`
`CASE WHEN l.subscriberkey LIKE '%@%' THEN 0 ELSE 1 END as HasSubKey,`
`l.subscriberkey,`
`l.emailaddress,`
`getdate() as UnsubscribedDate,`
`'System' AS Source,`
`GETDATE() as DateAdded`
`FROM _ListSubscribers l`
`WHERE listid = '501'`
`AND l.status = 'Unsubscribed'`

`UNION`

`SELECT`
`0 as HasSubKey,`
`a.[email address] as SubscriberKey,`
`a.[email address] as emailaddress,`
`a.[date added] as UnsubscribedDate,`
`'Import' AS Source,`
`a.[date added] as DateAdded`
`FROM  [Unsubscribed from MailChimp] a`
`) z`

`GROUP BY `
`z.SubscriberKey,`
`z.EmailAddress,`
`z.Source,`
`z.HasSubKey`
`) x`

`WHERE x.ranking = 1`