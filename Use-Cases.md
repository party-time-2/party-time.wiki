Use Cases der Veranstalter

@startuml
left to right direction

package "Nutzer der Plattform"{
  actor Veranstalter as v

}
package Plattform{
  usecase "Events anlegen" as UC1
  usecase "Events bearbeiten" as UC2
  usecase "Events löschen" as UC3
  usecase "Gäste einladen" as UC4
  usecase "Gäste ausladen" as UC5
  usecase "Teilnehmer überblicken" as UC6
}
v --> UC1
v --> UC2
v --> UC3
v --> UC4
v --> UC5
v --> UC6
@enduml