
# 𝗖𝗘𝗣𝗔 𝗘𝘃𝗲𝗻𝘁 𝗥𝗲𝗰𝗼𝗿𝗱𝗲𝗿 — 𝗙𝗿𝗼𝗺 𝗦𝘆𝘀𝘁𝗲𝗺 𝗢𝗽𝗲𝗿𝗮𝘁𝗶𝗼𝗻 𝘁𝗼 𝗕𝗲𝗵𝗮𝘃𝗶𝗼𝘂𝗿𝗮𝗹 𝗔𝗻𝗮𝗹𝘆𝘀𝗶𝘀

As AdBuster PRO evolved, an important research question emerged:

How can we understand not only what a system detects and how it reacts, but also the sequence of events behind its decisions?

𝗔 𝘀𝘆𝘀𝘁𝗲𝗺 𝘀𝗵𝗼𝘂𝗹𝗱 𝗻𝗼𝘁 𝗼𝗻𝗹𝘆 𝗿𝗲𝗰𝗼𝗿𝗱 𝘄𝗵𝗮𝘁 𝗵𝗮𝗽𝗽𝗲𝗻𝗲𝗱. 𝗜𝘁 𝘀𝗵𝗼𝘂𝗹𝗱 𝗺𝗮𝗸𝗲 𝗶𝘁 𝗽𝗼𝘀𝘀𝗶𝗯𝗹𝗲 𝘁𝗼 𝘂𝗻𝗱𝗲𝗿𝘀𝘁𝗮𝗻𝗱 𝘄𝗵𝘆 𝗶𝘁 𝗵𝗮𝗽𝗽𝗲𝗻𝗲𝗱.

This led to the development of the 𝗖𝗘𝗣𝗔 𝗘𝘃𝗲𝗻𝘁 𝗥𝗲𝗰𝗼𝗿𝗱𝗲𝗿 — an experimental component introduced into the AdBuster PRO research architecture in September 2026.

Unlike ordinary console logging, the Event Recorder was designed to collect structured behavioural observations using:

▪ An in-memory event queue.
▪ A dedicated background writer thread.
▪ Batched SQLite database operations.
▪ SQLite Write-Ahead Logging (WAL).
▪ Session identifiers and UTC timestamps.
▪ Aggregation of repetitive command-related events.

Its purpose is to support investigations into the relationship between detection, context, decisions and system actions without unnecessarily interrupting the main audio-processing workflow.

𝗢𝗻𝗲 𝗶𝗺𝗽𝗼𝗿𝘁𝗮𝗻𝘁 𝗱𝗶𝘀𝘁𝗶𝗻𝗰𝘁𝗶𝗼𝗻:

A dispatched command is not proof of a physical device response.

For example, recording that a volume-down command was sent does not independently confirm that the television actually reduced its volume.

This separation between software decisions, command execution and confirmed external behaviour is essential when analysing system reliability.

The Event Recorder also introduces opportunities to investigate false detections, unnecessary reactions, repeated commands, context transitions and behavioural stability across complete experimental sessions.

It does not make CEPA decisions or control the television. Its role is to observe, record and provide evidence for later analysis.

𝗧𝗵𝗲 𝗯𝗿𝗼𝗮𝗱𝗲𝗿 𝗽𝗿𝗶𝗻𝗰𝗶𝗽𝗹𝗲 𝗿𝗲𝗺𝗮𝗶𝗻𝘀 𝗰𝗲𝗻𝘁𝗿𝗮𝗹 𝘁𝗼 𝗖𝗘𝗣𝗔 𝗟𝗼𝗴𝗶𝗰:

𝗗𝗲𝘁𝗲𝗰𝘁𝗶𝗼𝗻 𝗶𝘀 𝗲𝗮𝘀𝘆. 𝗨𝗻𝗱𝗲𝗿𝘀𝘁𝗮𝗻𝗱𝗶𝗻𝗴 𝗯𝗲𝗵𝗮𝘃𝗶𝗼𝘂𝗿 𝗶𝘀 𝗺𝘂𝗰𝗵 𝗵𝗮𝗿𝗱𝗲𝗿.

© 2026 D.P-G. | AdBuster Research Labs, Dublin
