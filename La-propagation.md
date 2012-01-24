## Boucle principale

![SearchLoop -> PropEngine : propagate
loop fix point
loop execute all
PropEngine -> FineRecorder : 
note right of FineRecorder : execute
FineRecorder -> PropEngine :
end
loop execute one
PropEngine -> CoarseRecorder : 
note right of CoarseRecorder : execute
CoarseRecorder -> PropEngine :
end
end
PropEngine -> SearchLoop :](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=U2VhcmNoTG9vcCAtPiBQcm9wRW5naW5lIDogcHJvcGFnYXRlCmxvb3AgZml4IHBvaW50AAkGZXhlY3V0ZSBhbGwKACwLLT4gRmluZVJlY29yZGVyIDogCm5vdGUgcmlnaHQgb2YADhAAQAcKACgNAHsPCmVuZABnDm9uZQBmD0NvYXJzAFwbAA8RAHEIACoPAGcUZW5kAIFUDwCCKws6&s=modern-blue)

## Gestion des événements fins

![PropEngine -> FineRecorder : execute
FineRecorder -> Propagator : propagate
note right of Propagator : filtering algo
Propagator -> Variable : modify
note right of Variable: update domain
Variable -> FineRecorder: notify all but CAUSE
note right of FineRecorder: lazy clear
note right of FineRecorder: record event
note right of FineRecorder: update delta monitor // last = size()
note right of FineRecorder: schedule
FineRecorder -> Variable :
Variable -> Propagator :
note right of Propagator : force propagation
Propagator -> CoarseRecorder : notify
note right of CoarseRecorder : lazy clear
note right of CoarseRecorder : record event
note right of CoarseRecorder : schedule
CoarseRecorder -> Propagator :
Propagator -> FineRecorder : 
note right of FineRecorder : unfreeze delta monitor // first = last = size()
FineRecorder -> PropEngine :](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=UHJvcEVuZ2luZSAtPiBGaW5lUmVjb3JkZXIgOiBleGVjdXRlCgAKDS0-IFByb3BhZ2F0b3IgOiBwAAYHZQpub3RlIHJpZ2h0IG9mABcOZmlsdGVyaW5nIGFsZ28KADYLLT4gVmFyaWFibGUgOiBtb2RpZnkAOw8AGAg6IHVwZGF0ZSBkb21haW4KAC8JAIErDzogbm90aWZ5IGFsbCBidXQgQ0FVU0UAgRAPACMObGF6eSBjbGVhcgAKHXIAghcFIGV2ZW50ADMdAIEhCGVsdGEgbW9uaXRvciAvLyBsYXN0ID0gc2l6ZSgpAHUdc2NoZWR1bACCaxIAgiQKAIF0DQCDCAwAgm0db3JjZQCDLAlpb24Agn4PQ29hcnMAg3kMAIJGBgCDTg8AFREAgigZAD8RAIIpGwBrEQCBfAkAgQcPAIFgEACEQg4AhTcPAINeGyA6IHVuZnJlZXoAgxkTZmlyAIMoBQCDJg4AhXgUAIY6Bzo&s=modern-blue)

## Gestion des événements vulgaires

![PropEngine -> CoarseRecorder : execute one
note right of CoarseRecorder : activate if necessary
note right of CoarseRecorder : promote event if fine events scheduled
CoarseRecorder -> Propagator : propagate
note right of Propagator : filtering algo
Propagator -> Variable : modify
note right of Variable: update domain
Variable -> FineRecorder: notify all but CAUSE
note right of FineRecorder: lazy clear
note right of FineRecorder: record event
note right of FineRecorder: update delta monitor // last = size()
note right of FineRecorder: schedule
FineRecorder -> Variable :
Variable -> Propagator :
Propagator -> CoarseRecorder : 
CoarseRecorder -> FineRecorder : virtually execute
note right of FineRecorder : clear event
note right of FineRecorder : unfreeze delta monitor
note right of FineRecorder : unschedule
FineRecorder -> CoarseRecorder : 
CoarseRecorder -> PropEngine :](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=UHJvcEVuZ2luZSAtPiBDb2Fyc2VSZWNvcmRlciA6IGV4ZWN1dGUgb25lCm5vdGUgcmlnaHQgb2YAGRJhY3RpdmF0ZSBpZiBuZWNlc3NhcnkAFSBwcm9tb3RlIGV2ZW50IGlmIGZpbgAHB3Mgc2NoZWR1bGVkCgCBCQ8tPiBQcm9wYWdhdG8APwcACAUAgRQQABgNZmlsdGVyaW5nIGFsZ28KADYLLT4gVmFyaWFibGUgOiBtb2RpZgCBKRAAGAg6IHVwZGF0ZSBkb21haW4KAC8JLT4gRmluAIIyCTogbm90aWZ5IGFsbCBidXQgQ0FVU0UAgjQPACMObGF6eSBjbGVhcgAKHXIAgxgFAIIrBgAzHQCBIQhlbHRhIG1vbml0b3IgLy8gbGFzdCA9IHNpemUoKQB1HQCCeAgKAIFODACCIA4AgXQNAIMIDACCUQ8AhEgRAINAEwBZDTogdmlydHVhbGx5AIR9CACCIxsgOgCCNAYAgXYhIDogdW5mcmVlegCCCw8AFCAAgXMZAIE2JACGWgs6&s=modern-blue)

## Vue globale
![SearchLoop -> PropEngine : fix point
loop until FP reached
PropEngine -> FineRecorder : execute one by one
note right of FineRecorder : freeze delta monitor
FineRecorder -> Propagator : propagate
note right of Propagator : filtering algo
Propagator -> Variable : modify
note right of Variable: update domain
Variable -> FineRecorder: notify all but CAUSE
note right of FineRecorder: lazy clear
note right of FineRecorder: record event
note right of FineRecorder: update delta monitor // last = size()
note right of FineRecorder: schedule
FineRecorder -> Variable :
Variable -> Propagator :
note right of Propagator : force propagation
Propagator -> CoarseRecorder : notify
note right of CoarseRecorder : lazy clear
note right of CoarseRecorder : record event
note right of CoarseRecorder : schedule
CoarseRecorder -> Propagator :
Propagator -> FineRecorder : 
note right of FineRecorder : unfreeze delta monitor // first = last = size()
FineRecorder -> PropEngine :
PropEngine -> CoarseRecorder : execute one
note right of CoarseRecorder : activate if necessary
note right of CoarseRecorder : promote event if fine events scheduled
note right of CoarseRecorder : propagate Propagator //...
CoarseRecorder -> FineRecorder : virtually execute
note right of FineRecorder : clear event
note right of FineRecorder : unfreeze delta monitor
note right of FineRecorder : unschedule
FineRecorder -> CoarseRecorder : 
CoarseRecorder -> PropEngine :
end
PropEngine -> SearchLoop :](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=U2VhcmNoTG9vcCAtPiBQcm9wRW5naW5lIDogZml4IHBvaW50Cmxvb3AgdW50aWwgRlAgcmVhY2hlZAoAIgstPiBGaW5lUmVjb3JkZXIgOiBleGVjdXRlIG9uZSBieSBvbmUKbm90ZSByaWdodCBvZgAgEGZyZWV6ZSBkZWx0YSBtb25pdG9yCgBHDQCBGAdhZ2F0b3IgOiBwAAYHAEkQABgNZmlsdGVyaW5nIGFsZ28AgS4FADoHLT4gVmFyaWFibGUgOiBtb2RpZnkAgRQPABgIOiB1cGRhdGUgZG9tYWluCgAvCQCBaA86IG5vdGlmeSBhbGwgYnV0IENBVVNFAIFdGzogbGF6eSBjbGVhcgAKHXIAglQFIGV2ZW50ADMdAIEhCACCOwwgLy8gbGFzdCA9IHNpemUoKQB1HXNjaGVkdWxlAIJsEQCCJAoAgXQNAIMIDACCbR1vcmNlAIMsCWlvbgCCfg9Db2FycwCENgwAgkYGAIQnDwAVEQCCKBkAPxEAgikbAGsRAIF8CQCBBw8AgWAQAIRCDgCFdA8AhVMedW4AhV8UIC8vIGZpcgCDKAUAgyYOAIV4FACHIwgAhnwPAII6EQCHAgsAgjAgYWN0aXZhdGUgaWYgbmVjZXNzYXIAgmQhcHJvbW90ZQCFGgYgaWYgZmluAAcHcwCESAlkACMjAIdLBgCHXAwvLy4uLgCCdBMAiGAPdmlydHVhbGx5AIhxCACIUB4Ahm0FAIYuIQCDDRkAgzogAIYrGQCFVBEAhEoXAINQCWVuAIpYEACLJgs6&s=modern-blue)