# Skypemöte

Närvarande: Anders Öhlund, Lars Klintell, Marcus Sonestedt

## Att åtgärda

- [ ] [#45](https://github.com/marcusl/t13activityweb/issues/45) utlämnat guldkort påverkar avbokningsförfarande, kanske.. visa tydligt i guit. Tillåt avbokningar innan man fått det? 
- [ ] [#43](https://github.com/marcusl/t13activityweb/issues/43) inkludera koordinator i SMS meddelanden till medlemmar 
- [ ] [#44](https://github.com/marcusl/t13activityweb/issues/44) notifiera koordinator vid avbokningshändelser på aktiviteten 


## Större puckar

- [ ] släpp in fler på externa tjänster  (har bjudit in Klintell till Twilio)
- [ ] flytta bet till klubbens kreditkort
- [ ] styr om domänen
- [ ] fixa så filer fungerar på händelser mm #41
- [ ] editera inställningar (minsta bokad vikt) via admin gränssnittet #42

# Under observation

- [ ] krash vid manipulering av "ADR approved" fält från admin -- tog bort datamodell-begräsning
- [ ] Avbokningsgodkännade - smäller om telefonnummer saknas i SMS hantering --- mitigerat?
- [ ] Allmän startinfo på startsidan, Öhlund skickar text till Marcus --- går att ändra i admin nu, saknar text
- [ ] lägg till tidigast bokningsbara datum per aktivitet

# Fixade punkter

- [x] visa "aktivitetskoordinator" i UI
- [x] bekräfta guldkort utlämnnat flagga i admin-gui:t -> guldkortsnummer
- [x] visa antalet bokade/utförda aktiviteter (för nuvarande år) i admin-medlems vyn
- [x] visa bokade aktivteter för nuvarande år på medlemmen
- [x] Email-verifiering visar fel mailaddress!
- [x] tooltips hamnar bakom kanender/tabell vy -... och utanför skärm vid mobiläge
- [x] Avbokningar visar inte vem som är bokad!
- [x] första siffran på avbokingar skall visa obesvarade avbokningar
- [x] notifiera alla två dagar innan via sms/mail - task upplagd - behöver testas!
- [x] filtrera uppgiftsvyn i admin
- [x] ta bort begränsning om att admin inte kan avboka sig själva
- [x] vid bokning, återgå automatiskt till "mina uppgifter" och highlighta uppgiften litegrann
