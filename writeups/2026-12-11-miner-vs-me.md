🏆 How I Defeated a Miner That Thought It Was Smarter Than Me (It Was, But Not for Long)
Date: December 11, 2026
Target: Lenovo laptop, Windows 11, naive owner
Opponent: Trojan-miner with kernel-level drivers, twin services, and a love for random names
Result: Victory. The fan is silent. My fingers are shaking, but they're typing.

Prologue: "Why Is It So Loud?"
It all started when my laptop fan decided it was a Boeing turbine. At first I thought, "Well, Windows 11, updates, everything's fine." Then I looked at Task Manager. CPU was pegged at 100%, and among the processes stood a mysterious dialer.exe.

"Oh," I thought, "probably a system phone dialer. Making a call. Maybe to Windows support?"

It wasn't calling support. It was mining.

Chapter 1. Meeting the Neighbors in ProgramData
Looking into C:\ProgramData, I found two folders named quoeempmsyss and kjbllzxhemsv. At first I thought they were mine. Maybe I created them? Maybe they're cache for something useful?

No. Inside were mwdlbdwbmuoz.exe and gejsaszhganj.exe. I tried to pronounce those names out loud — and summoned a demon. The demon was busy mining.

There were also services DBKXYXXW and IEQRBDFM. I tried to disable them. They looked at me like I was a person trying to close a door, and the door is a virus, and I am me. The status "Disabled" switched back to "Automatic" faster than I could say "please."

Chapter 2. The Battle for msconfig
I opened msconfig. It threw a file system error.

I opened tasklist. The window closed itself.

I opened PowerShell. It crashed with code 0xc0000005.

I realized the virus wasn't just sitting in the system — it had read my writeups and knew I was a beginner.

So I tried a trick: I booted into Safe Mode. The virus didn't work there, because in Safe Mode even viruses practice social distancing.

Chapter 3. Drivers in TEMP, or "Why Is There a .sys File in a Temporary Folder?"
CureIt! in Safe Mode found two "friends": rkydcaxhvvrf.sys and ldcgprsaovil.sys — in C:\Windows\TEMP.

That's like finding someone sleeping in an airport with a sign saying "I'm just passing through." Legitimate drivers don't live in TEMP. Legitimate drivers live in System32 and pay a mortgage.

I deleted them. Then I checked the registry. Then I deleted services DBKXYXXW and IEQRBDFM via regedit. Then CureIt! said "no threats found." Then KVRT said the same. Then Defender said the same.

Three independent sources said "clean." I felt like the hero of a movie where everyone says "he's clean," and he's standing there with an axe.

Chapter 4. Empty Folders and .sdb Files: "Is This Mine?"
After cleaning, empty folders quoeempmsyss and kjbllzxhemsv remained. I checked them with hidden files enabled. Empty.

But in TEMP there were .sdb files left. I checked the registry for InstalledSDB. The folder wasn't there. That means the shim wasn't installed. The virus tried, but failed. Like my Spanish.

I deleted the .sdb files. They didn't resist. They probably realized they'd lost.

Epilogue: Silence
Now the fan is silent. dialer.exe no longer appears with new PIDs. msconfig opens. PowerShell works.

I don't know what was in those .exe files. Maybe a miner. Maybe something worse. But I know one thing: if a virus comes back after deletion, you haven't removed the root. The root was in the services and drivers. I pulled it out.

And I also understood why cybersecurity pays not for "clicking delete," but for understanding where the virus hides. Today I understand that better than yesterday.

The fan is silent. That's the best sound after a week of war.

P.S. If you're reading this and your fan is loud — check C:\ProgramData. Just check. I'm not forcing you. But check.
