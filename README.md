<div align="center">

# Addictive Keys: Expressive Workflow — Video Tool

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://Melvars-hub.github.io/addictive-keys-piano/)

[![installs](https://img.shields.io/badge/Installs-412-a855f7?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-5%2B-9333ea?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_11-7c3aed?style=social&labelColor=0d1117)]()

</div>

---

Addictive Keys paints five distinct voices—,,,, bass—directly into your DAW's channel strip, letting a single instance carry a session from intimate ballad to layered arrangement. Each model streams its sample set from disk while a physical modeling stage adds pedal noise, so the tone breathes rather than repeats. Routing splits dry reverb buses across separate outputs, giving you independent faders close clarity room ambience without committing to a print. Velocity curves, MIDI learn mappings, tagged presets travel the project, keeping the workflow visual repeatable from first take to final mix.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Five voices under one roof** — flip between concert,,,, bass from a single instance, no reloading, no session interruption.
- **Modeled layer** — the sampled foundation gets a physical-modeling stage stacked on top, adding string movement, pedal mechanics, release tails that make held notes breathe.
- **Split-bus routing** — dry signal reverb return travel on separate DAW channels, so you can compress the close while keeping the room untouched.
- **MIDI learn mapping** — tie any continuous controller to filter cutoff, reverb blend, or pedal depth, then save the mapping alongside your project.
- **Tagged preset browser** — sort factory user presets by, mood, microphone placement to land on a starting tone in seconds rather than scrolling.
- **Standalone performance mode** — launch without a host, pick an ASIO device, play from the on-screen practice or a stripped-down live rig.
- **On-demand sample streaming** — tails load from disk as needed, keeping memory predictable across long, layered sessions.
- **Per-model velocity curve editor** — reshape how MIDI velocity translates to dynamics each voice, the curve travels the preset.

## How it works

Addictive Keys thinks in layers. Every note you play passes through two engines working in tandem: a sampled core that carries the recorded body of the, a modeling stage that paints in the space around it — string, pedal mechanics, release tails that breathe after your fingers lift. The sampled layer gives you the photograph; the model gives you the air in the room.

The signal path is deliberately visual. Open the interface you're looking at a top-down view of the: microphone positions sit around the body like stage marks, each one a draggable point you can slide closer to the strings, further from the lid, or off-axis a darker capture. Two blend in real time — nudge the close pair attack, pull the room pair up depth. Nothing is baked in; every position is a live decision you can revisit mid-session.

From there, the chain flows left to right. Tone shaping happens before the reverb send, so your EQ moves the dry while the reverb bus stays independently addressable in a multi-out host. In a single-output setup the same controls collapse into one stereo image, but the routing split remains available the moment you need to process the wet dry halves on separate DAW channels.

Velocity is treated as a drawing surface, not a fixed law. The curve editor lets you bend the response per model — flatten it even dynamics in a dense arrangement, steepen it expressive solo takes — the shape travels the preset, so a session recalls the exact touch you dialed in.

Preset browsing mirrors the same visual logic: filter by, mood, character, the browser previews each candidate without unloading your current instance. Switching between the,,,, Bass is a tab change, not a reload — the engine swaps sample sets remaps the modeling layer underneath in one gesture.

practice live work, the standalone host runs the identical engine an on-screen direct device selection, so the sound you shaped in the travels to the stage unchanged.

## Workflow

Start by opening the plugin in your DAW selecting an model from the preset browser, tagged by microphone position character. The interface is built around a visual feedback loop: play a phrase, watch the velocity curve meters respond, then reshape them the curve editor until the dynamics feel right under your fingers.

Route the dry reverb buses to separate channels in a multi-out host so you can shape each one independently, then bind your controller to filter cutoff, reverb mix, or pedal amount through the MIDI learn panel. Everything you map save travels the preset, so a session you build once is a session you can recall anywhere.

quick sketching, switch the engine to modeled mode to keep RAM predictable while arranging, flip to hybrid when you track the final take. Standalone mode an ASIO driver on-screen gives you the same content library practice or a live rig, no project file required. Think of the workflow as a loop: audition, refine, route, perform, save the result as a preset you can return to.

## FAQ

### Does Addictive Keys respond to MIDI CC automation every model parameter?

Every exposed control has a MIDI CC slot waiting assignment through the learn panel, your mappings persist to `%APPDATA%\Addictive Keys\Settings` so they survive a relaunch. In VST3 hosts, multi-out routing carries automation on each bus independently — so a reverb-send sweep on the dry bus won't smear the wet channel.

### Can I sketch ideas on Addictive Keys without opening a DAW?

The standalone executable is a full sketchpad: pick an ASIO or WASAPI device, pull up the on-screen, play. It draws from the same sample content license state as the plugin, so a patch you love in standalone opens identically inside your project later.

### Why does memory creep upward across a long session?

Sample streaming keeps a rolling window of tails in memory, so usage climbs toward the per-model ceiling shown in the engine comparison rather than jumping all at once. Switching to modeled mode or disabling streaming flattens the curve — at the cost of some of the sampled character. Watch the meter, not the clock.

### How do I get a natural, breathing feel out of the?

Three levers, in order of impact: reshape the velocity curve per model so your playing dynamics land where the samples are richest; nudge the pedal amount up until release tails bloom without washing the low end; then blend microphone positions to move the forward or back in the frame. Save the whole combination as a preset it travels the velocity curve attached.

### Why does the plugin seem invisible after a fresh install?

Almost always a scan-order issue — the host enumerated plugins before the VST3 folder finished writing. Trigger a full rescan in your DAW, confirm the `.vst3` folder sits in the common VST3 directory, re-run the plugin scan from an elevated prompt. A 32-bit host will never see it, so check that first if the rescan comes up empty.

### Is there anything in Addictive Keys I can use without paying a full license?

Yes — the standalone plugin both run in an evaluation state that lets you audition every model, explore the preset browser, test your routing MIDI mappings before committing. Think of it as an open door rather than a locked demo: the sound is fully there, activation simply removes the periodic interruptions once you decide the keys belong in your template.

### Can I keep working while the sample library streams from a slower drive?

It will function, but expect the occasional hitch when a model first loads its tails. Point the content path at an SSD the streaming engine stays ahead of your playing. If the machine is RAM-rich but storage-poor, force full preload instead — the trade is startup time uninterrupted takes.

## License

This project is released under the MIT License, every note you play carries that same spirit of openness it.

Think of the license as the room your music lives in: the walls are painted permissive terms, the door stays unlocked collaboration, the blueprint is available anyone who wants to study how the breathes. You are welcome to use Addictive Keys in personal sessions, commercial productions, scoring work, live rigs alike. You may shape it, extend it, fold it into your own tooling, or rebuild its voice into something entirely new.

If you redistribute the project or a modified version of it, keep the original copyright notice this license text intact, so the lineage of the work stays visible. The software is provided as is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness a particular purpose, noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability arising from, out of, or in connection the software or its use.

In short: play it, build it, pass it along, credit the source.