Welcome to the storprojekt20 wiki!

16/1 - Idag har jag egentligen bara bollat lite över vilka funktionaliteter jag kan lägga in och hur jag ska göra det. Jag har kommit fram till att jag ska fixa så att man inte kan "abusa" logginsystemet på något sätt så att den inte kan bli bruteforcead eller något. Jag ska även lägga till ett filtersystem så man kan filtrera vad man vill ha för varor.


6/2 - Idag har jag lagat min validering på uppladdningen av bilder. Jag har lagt till så att om filen är något annat än image-filer kommer den inte kunna laddas upp och så har jag gjort att alla filer är max 2MB stora. Det jag gjorde för att ta reda på det är att jag öppnade min server för alla i klassen och lät de gå in och prova och därmed missbrukade de sidan och på så sätt hittade jag svagheter som jag måste lösa, därav ändringen av valideringen för uppladdning. Nästa gång ska jag fixa så att man inte kan missbruka inloggsystemet så att valideringen ligger mer på server-side och inte client-side som majoriteten av det ligger nu. T.ex kan man nu stänga av required taggen i Html och därmed kan man skapa ett konto utan t.ex mail, lösenord eller namn osv. Det ska jag fixa nästa gång.

10/3 - Jag har inte skrivit här på ett tag av den anledning att jag glömt bort det men en sjukt många saker har hänt sen dess så låt mig ta dig igenom alla ändringar.
* Lagat serversidad autentisiering för inlogg och registrering

* Gjort om databasstrukturen och lagt till en många till många relation med kategorier och listings
* Skrivit om en hel del kod för att funka med nya databasstrukturen
* Gjort om app.rb till app.rb och model.rb för att få MVC
* Gjort serversidad koll om kategorier vid uppladdning av list
* Fixat inlägg in i relationstabellen
* Lagat några buggar såsom att kategorier försvinner vid listing eller t.ex. inlägg in i databasen var fel.

