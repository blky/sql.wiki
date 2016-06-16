#### dynamic pivotal table

`DECLARE @sql AS NVARCHAR(2000);`

`DECLARE @col AS NVARCHAR(2000);`

`SELECT @col = ISNULL(@col + ', ', '')+ QUOTENAME(Kits_Type_Id)`

`from (`

`SELECT distinct Kits_Type_Id FROM CONFIG.Config_Message_DepotLowInventory`

`) kitType`

`set @sql =`

`N' select st.SITE_NUMBER, mylist.* from (select * from (SELECT Site_Id ,Kits_Type_Id,Quantity FROM CONFIG.Config_Message_DepotLowInventory`

`) src PIVOT(`

`SUM(Quantity)`

`FOR Kits_Type_Id IN (' + @col + ')`

`) AS piv ) as mylist`

`join sites st on st.site_id = mylist.Site_Id';`

`EXEC sp_executesql @sql;`