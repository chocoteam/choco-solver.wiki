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