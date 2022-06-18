This is a curated list of useful commands, the full list can be found over at the [Modular Encounters Wiki](https://github.com/MeridiusIX/Modular-Encounters-Systems/wiki)

## GetAllProfiles

\/MES.Info.GetAllProfiles Copies loaded profiles to the clipboard

## GetDiagnostics

\/MES.Info.GetDiagnostics Copies detailed diagnostic data to the clipboard, including mods, settings, spawn eligibility and environment data.

## RemoveAllNpcs

\/MES.Debug.RemoveAllNpcs

## Get Eligible Spawns At Position

\/MES.Info.GetEligibleSpawnsAtPosition

\/MES.GESAP

## Get Threat Score

\/MES.Info.GetThreatScore

\/MES.GTS

## Spawn Planetary Installation

\/MES.Spawn.PlanetaryInstallation

\/MES.SPI

or 

\/MES.SPI.\<SubtypeId\>

## Get Spawn Record

\/MES.IGLSD.SpawnRecord returns recent spawn attempts and reason for failure

## Threat handicap
/MES.Settings.General.ThreatReductionHandicap.Value allows you to adjust your threat score, negative values increase threat score


## Set Sandbox Variables
/MES.Debug.ChangeBool.AS2-No-Turrets.true disables turrets on new spawns

/MES.Debug.ChangeBool.AS2-No-Bots.true disables bots on new spawns

This affects new spawns only, if bots or turrets have already been spawned they will remain active 