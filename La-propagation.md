![SearchLoop -> PropEngine : fix point
PropEngine -> FineRecorder : execute one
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
Propagator -> FineRecorder : 
note right of FineRecorder : unfreeze delta monitor // first = last = size()
FineRecorder -> PropEngine :
PropEngine -> SearchLoop :](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=U2VhcmNoTG9vcCAtPiBQcm9wRW5naW5lIDogZml4IHBvaW50CgAMCy0-IEZpbmVSZWNvcmRlciA6IGV4ZWN1dGUgb25lCm5vdGUgcmlnaHQgb2YAGRBmcmVlemUgZGVsdGEgbW9uaXRvcgoAQA0AewdhZ2F0b3IgOiBwAAYHAEkQABgNZmlsdGVyaW5nIGFsZ28AgScFADoHLT4gVmFyaWFibGUgOiBtb2RpZnkAgRQPABgIOiB1cGRhdGUgZG9tYWluCgAvCQCBYQ86IG5vdGlmeSBhbGwgYnV0IENBVVNFAIFdGzogbGF6eSBjbGVhcgAKHXIAgk0FIGV2ZW50ADMdAIEhCACCOwwgLy8gbGFzdCA9IHNpemUoKQB1HXNjaGVkdWxlAIJsEQCCJAoAgXQNAIMIDACCUQ8Ag30PAINjHnVuAINvFCAvLyBmaXIAgTgFAIE2DgCECBQAhRYIAIUFDwCFPAs6&s=napkin)