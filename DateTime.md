# Операции с датой и временем

--=========================================================
### Табличная функция для генерации диапазона дат

CREATE FUNCTION [dbo].[DateList](@from DATE, @till DATE)
RETURNS @list TABLE (dt DATE)
BEGIN
	WHILE @from <= @till BEGIN
		INSERT @list(dt) VALUES(@from)
		
		SET @from = DATEADD(day, 1, @from)
	END
	
	RETURN
END
GO

--==========================================================
### Расширение таблицы дат

SET language Russian

select 
	dt Дата, 
	year(dt) Год, 
	format(dt, 'MMM') + '''' + format(dt, 'yy') Месяц, 
	format(dt, 'yyyyMM') [Месяц Порядок], 
	format(dt, 'MMM') [Месяц1],
	format(dt, 'MM') [Месяц2],
	DATEPART(week, dt) Неделя,
	DATEPART(QUARTER, dt) Квартал
into Dates
from dbo.DateList('2018-01-01', '2020-12-31')