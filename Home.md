Welcome to the storprojekt20 wiki!

16/1 - Idag har jag egentligen bara bollat lite över vilka funktionaliteter jag kan lägga in och hur jag ska göra det. Jag har kommit fram till att jag ska fixa så att man inte kan "abusa" logginsystemet på något sätt så att den inte kan bli bruteforcead eller något. Jag ska även lägga till ett filtersystem så man kan filtrera vad man vill ha för varor.


6/2 - Idag har jag lagat min validering på uppladdningen av bilder. Jag har lagt till så att om filen är något annat än image-filer kommer den inte kunna laddas upp och så har jag gjort att alla filer är max 2MB stora. Det jag gjorde för att ta reda på det är att jag öppnade min server för alla i klassen och lät de gå in och prova och därmed missbrukade de sidan och på så sätt hittade jag svagheter som jag måste lösa, därav ändringen av valideringen för uppladdning. Nästa gång ska jag fixa så att man inte kan missbruka inloggsystemet så att valideringen ligger mer på server-side och inte client-side som majoriteten av det ligger nu. T.ex kan man nu stänga av required taggen i Html och därmed kan man skapa ett konto utan t.ex mail, lösenord eller namn osv. Det ska jag fixa nästa gång.

10/3 - Jag har inte skrivit här på ett tag av den anledning att jag glömt bort det men en sjukt många saker har hänt sen dess så låt mig ta dig igenom alla ändringar.
* Lagat serversidad autentisiering för inlogg och registrering.
Denna autentisiering blev fixad då man kunde lägga in ingenting in i databasen och att man kunde logga in som "null".

* Gjort om databasstrukturen och lagt till en många till många relation med kategorier och listings.
Gjorde om databasstrukturen till den som visas i ER-diagrammet. Jag la till en relationstabell mellan listing och kategorier så att man kan ha koll på vilken listing som har vilken kategori osv. Denna relationstabell skapade en kardinalitet mellan listingsen och kategorierna.

* Skrivit om en hel del kod för att funka med nya databasstrukturen.
Eftersom jag ändrade databasstrukturen var det flera routes som inte fungerade. Dessa blev lagade genom att jag ändrade model.rb så att alla interaktioner med databasen blev rätt.

* Gjort om app.rb till app.rb och model.rb för att få MVC.
För att få MVC var jag tvungen att lägga till en model.rb som "MODEL" där all databasinteraktion sker. I "CONTROLLER" ligger app.rb där alla routes och sessions ligger.
* Gjort serversidad koll om kategorier vid uppladdning av list.
Eftersom man kunde lägga in egna kategorier genom att inspektera element på webbsidan så var jag tvungen att lägga in en serversidad koll så att man bara kan välja de kategorier som finns i listan och om man försöker lägga in en egen genom inspektera element blir man redirectad till en sida som säger att man inte får lägga in en egen.

* Fixat inlägg in i relationstabellen.
Jag hade inte riktigt fixat att när man la upp en listing så lades inget in i relationstabellen så att jag var tvungen att lösa det genom att jag tog ut den senaste listingen som lades upp och kategorin som användes.

* Lagat några buggar såsom att kategorier försvinner vid listing eller t.ex. inlägg in i databasen var fel.
Det var ett problem med att i min "webshop.slim" ville kategorierna inte visas vid listings och jag löste det genom att jag skickade med en lista av alla kategorier i array-form istället för hash-form och tog indexet av den kategorin som fanns i relationstabellen.

26/3 - Idag har jag haft feedback samtal med Willbas och har därmed lagat mitt MVC eftersom det fanns lite skräpkod kvar i app.rb som skulle legat i model.rb. Jag har även gjort alla slim error filer till en enda error fil med hjälp av sessions där error-meddelandet och routen skickas med till en slim fil.

03/4 - Idag har jag spenderat nästan hela lektionen på att fixa lite mer CRUD-funktionalitet på min hemsida. Användare som äger en listing kan nu uppdatera denna om man vill lägga till mer information eller liknande samt ta bort sin egen listing om de vill. Admins kan nu ta bort allas listing ifall den "strider mot reglerna".

04/4 - Idag har jag gjort fixat restful routes i min applikation genom att gruppera de mesta CRUD-funktionalitet till webshoppen i en mapp och användar-funktionalitet såsom login och registrering i en map som "users". Jag har även gjort att alla admins kan ta bort användare men kan inte ta bort andra admins. Man kan även nu logga ut och jag har skapat en "profil"-sida där man kan se avatar och byta den. Där kan man även se alla sina listings man har uppe samt ta bort och ändra den om man vill.





