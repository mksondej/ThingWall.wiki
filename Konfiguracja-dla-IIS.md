#Konfiguracja IIS

Chociaż uruchamianie projektu bezpośrednio w Visual Studio wymaga najmniej wysiłku i praktycznie zerowej konfiguracji systemu, zdecydowanie nie jest to optymalny sposób tworzenia aplikacji webowych. Znacznie częściej ustawia się pełny serwer IIS, który zawsze będzie hostował najnowszą wersję naszej aplikacji, nawet bez uruchomionego Visual Studio. Oznacza to, że wiele zmian wprowadzonych w kodzi będzie natychmiastowo widoczne w przeglądarce po odświeżeniu strony.

Dla naszego projektu konfiguracja przebiega w następujący sposób.

##1. Włączamy funkcję IIS systemu operacyjnego.

Wchodzimy do: Panel sterowania -> Programy i funkcje -> Włącz i wyłącz funkcje systemu Windows. Następnie zaznaczamy i instalujemy opcje wyróżnione na poniższym zdjęciu:

![Wymagane funkcje systemu](images/iis/funkcje.jpg)

##2. Konfigurujemy projekt

Po zainstalowaniu wymaganych funkcji systemu wchodzimy do Visual Studio, otwieramy solucję naszego projektu i wchodzimy do właściwości projektu głównego strony, o tego:

![Projekt główny strony](images/iis/thingwall.jpg)

Po lewej wybieramy sekcję "Web" i modyfikujemy sekcję "Servers" wg. poniższego zrzutu:

![Ustawienia projektu](images/iis/projekt.jpg)

Po ustawieniu adresu klikamy przycisk "Create Virtual Directory".
Gotowe! Po otwarciu przeglądarki i wpisaniu adresu powinniśmy zobaczyć naszą stronę.
W tym momencie, po wprowadzeniu zmian w kodzie nie musicie już "uruchamiać" strony przyciskiem wewnątrz Visual Studio. Przycisk ten jednak pozwoli Wam podłączyć debugger do działającej strony, dzięki czemu będziecie mogli np. wykonywać krok po kroku czy badać zmieniające się wartości zmiennych.

##3. [Opcjonalne] Włączamy usługę stanu

W niektórych projektach korzysta się z wbudowanej w ASP.NET usługi pozwalającej na przechowywanie stanu aplikacji (np. sesji użytkowników) bez użycia bazy danych i zmiennych statycznych. Jeśli przy próbie uruchomienia strony widzicie błędy związane z "ASP.NET State service", włączcie usługę systemową "aspnet_state".

W tym celu skrótem CTRL+SHIFT+ESC wchodzicie do Menedżera zadań, przechodzicie do ostatniej zakładki Usług i aktywujecie poniższą usługę:

![Uruchamianie usługi](images/iis/state.jpg)

Teraz już powinno wszystko działać :)