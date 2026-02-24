Link do wyzwania - https://crackmes.one/crackme/6999f719c1756e2381cffa34 
Zachęcam do spróbowania przed rozpoczęciem czytania moich wypocin xd
Do analizy wykorzystano program binaryninja oraz maszynę wirtualną FraleVM.

Z racji, że, jeżeli chdozi o reverse engineering binarek jestem Jaroszem, w celu zrozumeinia pewnych logik w kodzie pomagał mi chat GPT. Zasze staram się używać go jak najmniej, ale od czegoś trzeba zacząć ;)

Pobrany plik nosił nazwę license.exe. 

<img width="1125" height="376" alt="image" src="https://github.com/user-attachments/assets/0f0a0923-bcca-488f-bc04-f54e5c489e06" />

Po uruchomieniu aplikacji wykonuje ona zapytanie do użytkownika o hasło. W przypadku wpisania złego hasła wyświetla się poniższy komunikat

<img width="611" height="217" alt="image" src="https://github.com/user-attachments/assets/0f6d8d1e-6a53-434d-ba4b-29dc067ed366" />

Wykorzystajmy tę informację i poszukajmy punktu wejścia w kodzie. W tym celu znajdźmy kod, w którym wykorzystywane są wyzej wymienione ciągi.

<img width="723" height="249" alt="image" src="https://github.com/user-attachments/assets/cc36ea17-3224-4fcb-b6c4-a53d08e390dd" />

Przejdźmy teraz do funkcji, która wykorzystuje ciągi znajdują ce się w tych tablicach danych.

<img width="785" height="597" alt="image" src="https://github.com/user-attachments/assets/504b863a-ddb8-4ca3-8926-5c13eedf0b52" />

Na samym początku weryfikowane są security_cookies. Są one odpowiedzialne za zabezpieczanei kodu przed buffer overflow

<img width="382" height="44" alt="image" src="https://github.com/user-attachments/assets/c88c94b5-2675-4ae9-869d-b7a64f520551" />

Następnie inicjowana jest pewna zmienna &var50. W sytuacji, w której zmienna istnieje kod przechodzi do części związanej z wpsianiem hasła oraz jego porównaniem. Jeżeli nei udało pobrać się zmeinnej wyświetlany jest komunikat "Could not read HWID (MachineGuid)". Czyżby hasło było zależne od MG?

<img width="622" height="463" alt="image" src="https://github.com/user-attachments/assets/96df185d-1e37-46e7-9469-99be772a8873" />

# j_sub_14000fef0

Wejdźmy do funkcji j_sub_14000fef0. j_ oznacza jump, czyli funkcja ta jest swojego rodzaju funkcją przejściową do faktycznej funkcji. W dalszej części bedzie to pomijane.

<img width="498" height="80" alt="image" src="https://github.com/user-attachments/assets/760ebbfe-8d0a-4cef-a0bc-88fde3811a5e" />

<img width="829" height="705" alt="image" src="https://github.com/user-attachments/assets/1d51ebca-2815-427c-b8ae-95629956c941" />

Na starcie kod inicjalizuje zmienną rejestru &var_158. Następnie otwiera gałąź -0xffffffff80000002 (co według chatu oznacza HKEY_LOCAL_MACHINE (HKLM)) SOFTWARE\Microsoft\Cryptography i zapisuej do wcześniej utworzonej zmiennej. Możemy zatem założyć, że zmienna var_158 odnosi się po prostu do docelowej gałęzi "HKLM\SOFTWARE\Microsoft\Cryptography".

<img width="549" height="215" alt="image" src="https://github.com/user-attachments/assets/c9ef5316-6a1c-46b0-8c9f-58eed9c96ee1" />

Następnie kod wczytuje do zmiennej data wartość gałęzi HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid. MachienGuid - unikalny, 128-bitowy ciąg znaków (identyfikator) zapisany w rejestrze systemu Windows, który służy do jednoznacznej identyfikacji konkretnej instalacji systemu operacyjnego na danym komputerze. 

<img width="634" height="182" alt="image" src="https://github.com/user-attachments/assets/e310abd8-b859-4c33-8965-164348d3da28" />

Wartość tego rejestru zapisywana jest do zmiennej, a następnei mapowana do %var_140. (Większość z tych funkcji p odrodze to funkcje systemowe, takie jak zapis do stringu, konwert stringu itp).

Następnie gałąź jest zamykana, a wartość rejestru zwracana jako result.

<img width="305" height="101" alt="image" src="https://github.com/user-attachments/assets/6d04b29f-1fcb-4b88-85d8-e7e9ffac5a74" />

Podsumowywując cała ta funkcja odpowiedzialna była za pobranie wartości MachienGuid i zapisaniu jej do zmiennej. Wróćm yzatem do głównego kodu.

# Powrót do głównej funkcji

<img width="663" height="584" alt="image" src="https://github.com/user-attachments/assets/ca688ba6-e13d-42b2-9a38-7806f32b6535" />

Po sprawdzeniu warunku istnienia &machine_guide program prosi użytkownika o wpisanie hasła, które przechowywane jest w zmiennej &var_30. Następnie jeżeli wynik funkcji j_sub_140010660(&input, &machine_guide) będzie równy 0, to program przyznaje dostęp do samego siebie.

<img width="526" height="202" alt="image" src="https://github.com/user-attachments/assets/35d9b914-0767-4f05-aaa8-67bd93a0039b" />

Przejdźmy zatem do funkcji porównawczej.

<img width="622" height="555" alt="image" src="https://github.com/user-attachments/assets/d8413a8c-72da-44bb-9ded-c16716d060e9" />

Wygląda nieźle xd, Zamieńmy zmienne, które psoiadamy na ich wartości. 

<img width="797" height="567" alt="image" src="https://github.com/user-attachments/assets/f4f20648-6c4b-4786-870d-4f10c2721fd9" />

Program inicjuje zmienne. Jedna z nich, wykorzystywane później, &var_70 tworzona jest z wykorzystaniem funkcji j_sub_1400105a0.

<img width="216" height="39" alt="image" src="https://github.com/user-attachments/assets/7f5f6ec4-4e6e-498e-ab79-1ec77135519e" />

## j_sub_1400105a0

<img width="562" height="315" alt="image" src="https://github.com/user-attachments/assets/294cb967-d548-4554-b1f8-c80015f640b1" />

Funkcja odpowiedzialna jest za odczytanie 3 bajtów z poszczególnych tablic a następnie wykonaniu na nich operacji XOR.

<img width="737" height="188" alt="image" src="https://github.com/user-attachments/assets/fbb681b9-be27-4e19-8dbd-739d626de549" />

Wartość zapisywana jest do zmiennej &var_30 i zwracana. Sprawdźmy co kryje się w tablicach.

<img width="1153" height="174" alt="image" src="https://github.com/user-attachments/assets/6c2b64f2-cb64-4ebf-8bd7-285f9da64ae0" />

Czyli do zmiennej w hex mamy 29 3f 39 28 3f 2e 6b 3f 2e. Za pomocą cyberchefa wykonajmy operację xor na danych.

<img width="865" height="564" alt="image" src="https://github.com/user-attachments/assets/f115b8be-e962-4c3d-95ba-df6af8af3da0" />

A więc funkcja zwraca ciąg secret123. Brzmi jak hasło hah. I teraz uwaga (to mi chat wytłumaczył). funkcja j_sub_140010f60 odpowiedzialna jest za połączenie 2 i 3 argumenty i zapisaniu go do 1. Natomiast j__printMemBlockData służy do zapisania 2 argumentu do pierwszego - w skrócie. Zatem mamy 

<img width="519" height="199" alt="image" src="https://github.com/user-attachments/assets/fd01b4c4-e7d1-4c92-acbf-26a79ea198b8" />

I to własnie te dwa stringi są porównywane. Input+MachineGuid i Secret123+MachineGuide. Zatem aby oba te stringi były sobie równe, Input musi być równy ciagowi secret123.

<img width="621" height="146" alt="image" src="https://github.com/user-attachments/assets/bb9bea7b-4144-445a-bcee-fc42c7933249" />

Sprawdźmy zatem hasło

<img width="569" height="142" alt="image" src="https://github.com/user-attachments/assets/92222174-b218-4909-8b77-b9c30c064ae3" />

A więc zwycięstwo :) 













