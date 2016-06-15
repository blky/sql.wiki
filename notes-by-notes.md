### CREATE TABLE 
`    CREATE TABLE [t10](`
`[id] [INT] NULL`
`)`

`DECLARE @cnt INT = 1`
`WHILE @cnt < 11`
`BEGIN`
`INSERT INTO t10 (id) VALUES (@cnt)`
`SET @cnt = @cnt + 1`
`END`
 
### from schema table 
 	

`SELECT ' select top 5 '' '' as [' + table_name + '], * from ' + TABLE_NAME FROM INFORMATION_SCHEMA.TABLES`

`where TABLE_SCHEMA like 'dbo' and TABLE_TYPE like 'BASE%' and TABLE_NAME like '%shipment%'`

### XML for single line output

`SELECT st.SITE_NUMBER,`

`(`

`SELECT pt.SCREENING_NUM + ',' FROM Patients pt`

`where pt.SITE_ID = st.SITE_ID`

`order by pt.SCREENING_NUM`

`for XML path ('')`

`)`

`FROM Sites st`

### COALESCE FUNC

`declare @scrNames nvarchar(255)`

`SELECT @scrNames = COALESCE (@scrNames,'' ) + pt.SCREENING_NUM + ',' FROM Patients pt`

`join Sites st on st.SITE_ID = pt.SITE_ID`

`where st.SITE_NUMBER =101`

`print @scrNames`