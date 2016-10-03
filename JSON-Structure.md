Perhaps we should create a JSON structure that acts as the translation source code. I don't really like XML, and that structure may be copyrighted anyway. If we use an autogenerator to patch the translation, 

The JSON structure could match what we already know and have: the KC3 translations. However, it has certain structural things that don't work great with applying to XMLs (different IDs, etc.)

## KC3 to KCV JSON

The first step is to update our translations using the upstream KC3 translations. Usually it's the ship descriptions that get updated.

Any newlines need to be added systematically by the script.

## KCV JSON to KCV XML

Then, the KCV JSON is injected into the XML. The compiler must provide the JP files themselves: that way, no copyrighted XML is used by us in the process.