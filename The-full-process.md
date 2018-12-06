This ordered steps are what happens when the `init` function is run on a bot instance (when you first run the script).

1. Individual readable input streams are initialised (for [[nlu]], [[srl]] and [[cva]]) that pipe to writable core stream.
1. Client instances created for adapters
1. Client instance events are linked via callbacks to input streams
1. Streams are attached to invoke core handlers
1. Core handlers call interaction context based on interaction type (voice, message, vision)
1. Interaction context produces request to invoke skills (if applicable)
1. Skill processes request and assigns handler via promise
1. Handler queries external/internal data services and gathers/processes data
1. Handler templates content using data, and sends to outputter
1. Outputter transforms content into format suitable for destination medium
1. Content returned/distributed as response via destination medium to relevant parties
1. Process logged/workflow finished
