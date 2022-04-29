~~~~sql
UPDATE stocktakingsummarygoods s INNER JOIN goodcountbalancecurrents b
ON s.GoodId=b.GoodId 
SET b.Count=s.CountFact
 WHERE s.StocktakingId=33 
~~~~
~~~~sql
UPDATE goodcountbalancecurrents b INNER JOIN
(SELECT ag.GoodId, SUM(ag.Count) AS Count FROM arrivalgoods ag WHERE ag.ArrivalId IN (619,620,621,623,618,608,610,611,612,613,615,616,617,622) GROUP BY ag.goodid) a
ON b.goodid=a.goodid
SET b.Count=b.Count + a.Count
~~~~

~~~~sql
UPDATE goodcountbalancecurrents b INNER JOIN
(SELECT wg.GoodId, SUM(wg.Count) AS Count FROM writeofgoods wg WHERE wg.WriteofId IN (155,154,153,152,151) GROUP BY wg.goodid) a
ON b.goodid=a.goodid
SET b.Count=b.Count - a.Count
~~~~

~~~~sql
UPDATE goodcountbalancecurrents b INNER JOIN
(SELECT s.GoodId, SUM(s.Count) AS Count FROM shiftsales s WHERE s.ShiftId IN (384,386,387) GROUP BY s.goodid) a
ON b.goodid=a.goodid
SET b.Count=b.Count - a.Count
~~~~