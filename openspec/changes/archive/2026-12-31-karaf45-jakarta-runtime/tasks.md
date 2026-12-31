## Tasks for judo-meta-asm

Part of feature: **karaf45-jakarta-runtime**

# judo-meta-asm (rank 4)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

The script is enough here; the module passed its tests with it (design D9). Keep the other `javax` packages.

- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3). Separate commit does not apply here: the orchestrator commits
- [x] Existing Pax Exam test passes on Karaf 4.5.1 (test-plan #TP-6)
- [x] The module build passes, with the command from the agent prompt

