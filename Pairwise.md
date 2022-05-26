Применение техники Pairwise для проверки работы функционала "Загрузка фото" в интернет-магазине Wildberries
***


**Инструмент**: ALLPAIRS Test Case Generation Tool



<html>
<body>Таблица для обработки</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Format | Size | HResolution (высота в пикс.) | VResolution (ширина в пикс.)
-- | -- | -- | --
JPG | 4 мб (значение в середине диапазона) | 7680 (формат 8К -максимальное разрешение, которое загружается) | 4320 (формат 8К -максимальное разрешение, которое загружается)
JPEG | 8388607Б (приграничное значение, на 1б меньше 8мб) | 7679 (приграничное значение) | 4319 (приграничное значение)
PNG | 8мб | 3840 (значение в середине диапазона) | 2160 (значение в середине диапазона)
BMP |   | 200 (логическая граница снизу) | 200 (логическая граница снизу)
GIF |   | 201 (приграничное значение) | 201(приграничное значение)

</div><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
</body>
</html>

**Входной файл**:  wildberries2.txt
![image](https://user-images.githubusercontent.com/105849606/170449113-0e69294e-192f-495e-aaaa-4e395ef6a147.png)

**Команда на выполнение** ..\allpairs.exe wildberries2.txt > result_wildberries2.txt

**Результат**: result_wildberries2.txt


