Do proměnné df uložte objekt typu pandas.DataFrame() s daty z csv souboru
Do proměnné forrest_gump uložte hodnoty z řádku, který má ve sloupci title hodnotu Forrest Gump (použijte metodu .loc)
Dataset omezte pouze na řádky, ve kterých je hodnota ve sloupci release_year >=2000





Vytvořte dataframe df_yearly, ve kterém agregujte (groupby) id (počet, tento sloupec pojmenujte pocet_id)

Do dataframe df_yearly přidejte sloupec "pocet_id_predchozi_rok", do kterého za pomoci metody shift
spočítejte počet id za předchozí rok (v našem případě se jedná o předchozí řádek)
Do dataframe df_yearly spočítejte rozdíl mezi pocet_id a pocet_id_predchozi_rok

Vytvořte kontingenční tabulku na základě dataframe df_yearly:
	- řádky: release_year
	- sloupce: kategorie_hodnoceni
	- hodnoty počet id


Vytvořte dataframe df_yearly_rating, z původního df použijte pouze sloupce release_year, tmdb_score
Vytvořte nový sloupec kategorie_hodnocení, do kterého za pomoci metody cut vytvořte biny [0,2,4,6,8,10] s parametrem right= False



Vytvořte sloupcový graf:
	- osa x: release_year
	- osa y:  počet id (hodnoty z agregovaného dataframe)

Do proměnné korelacni_koeficient spočítejte korelační koeficient (Pearsonův korelační koeficient) mezi imdb_score a tmb_score

Vizualizujte scatter plot, osa x = imbd_score, osa y = tmb_score

