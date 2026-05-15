# Laboratorium 4: Aplikacja Webowa w ASP.NET Core (Blazor) i ML.NET

##  Zrealizowane zadania

### Zadanie 1: Modyfikacja aplikacji pogodowej (Blazor)
Rozbudowa domyślnego szablonu strony `Weather.razor` o interaktywne funkcje:
* **Wydłużona prognoza:** Generowanie prognozy pogody na 10 dni wprzód.
* **Licznik ciepłych dni:** Dynamiczne zliczanie i wyświetlanie dni, w których temperatura przekracza 15°C.
* **Filtrowanie po temperaturze:** Przycisk pozwalający odfiltrować z tabeli dni chłodniejsze niż 15°C przy użyciu zapytań LINQ.
* **Filtrowanie tekstowe:** Pole tekstowe (wyszukiwarka) z podpiętym zdarzeniem `@oninput`, pozwalające na filtrowanie wierszy w czasie rzeczywistym na podstawie opisu pogody (Summary).
* **Reset filtrów:** Przycisk przywracający tabelę do pierwotnego stanu.

### Zadanie 2: Analiza nastroju (ML.NET)
Integracja technologii uczenia maszynowego z aplikacją webową w celu klasyfikacji tekstu (nastroju).
* **Model ML:** Wytrenowany lokalnie z wykorzystaniem narzędzia ML.NET Model Builder (technologia AutoML, czas treningu: 90 sekund).
* **Zbiór danych:** Model uczony na anglojęzycznych tweetach z serwisu Kaggle, przypisujący wypowiedziom polaryzację (Pozytywny / Negatywny).
* **Interfejs:** Nowa podstrona `/sentiment` z wyśrodkowanym, responsywnym formularzem.
* **Wyniki:** Po przeanalizowaniu tekstu aplikacja zwraca odpowiednią etykietę (wraz z kolorowym alertem Bootstrap i emotikonami) oraz obliczoną **pewność modelu (Score/Probability)** w procentach.
* **Nawigacja:** Podstrona zintegrowana z głównym menu bocznym, opatrzona odpowiednią ikoną z biblioteki Bootstrap Icons.

## 🛠️ Technologie i narzędzia
* **Język:** C# 12
* **Framework:** .NET 8.0 (Long Term Support)
* **Web:** ASP.NET Core Blazor (Interactive Server Render Mode)
* **AI / Machine Learning:** ML.NET, ML.NET Model Builder
* **Frontend:** HTML5, CSS3, Bootstrap 5

##  Uwagi do modelu ML.NET
Model sztucznej inteligencji został wytrenowany w bardzo krótkim czasie (90 sekund) na specyficznym zbiorze danych (wpisy z Twittera). Z tego powodu:
* Model najlepiej radzi sobie z tekstem w języku angielskim.
* W przypadku krótkich zdań lub słów, których model nie zdążył "poznać" podczas treningu, może on zwracać wyniki zbliżone do prawdopodobieństwa bazowego zbioru danych (ok. ~54% pewności). Jest to zjawisko spodziewane (underfitting) wynikające z ograniczeń czasowych laboratorium.
