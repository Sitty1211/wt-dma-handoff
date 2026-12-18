# M4 geometry batching: affected bounded observation

Clean source `54d4c741faa20eb9d7502334cb43d55fc5121496` ran Observe/Group for
20.133 seconds on the single existing owner, then exited:1931 valid /4 invalid
frames,zero input/reconnects/render errors. Selected4/13/26 code checks passed.
The retained projectile is complete,17 batches /122 requests /1114B,2.9149ms;
the same30mm/970m/s/0.4kg environment and inherited velocity are valid.

World reached final `parent_after`,9 batches /153 requests /2045B,1.8426ms,
then expired on its first final-parent context batch. The source total is34
batches /337 requests /3893B and expired on the unchanged aggregate deadline.
No complete bundle was published in this retained observation. This does not
prove zero successes among other probes: current summaries retain the last
probe, and the ordinary group's existing counters are not selected-source
counts. New bounded per-call counters are needed before reporting a success
rate;2-second status samples are not its denominator.

The diagnosis is now the *remaining original optional budget*: Group diagnostics
currently run after normal AIM publication and after the ordinary producer's
separate source poll. Selected's independent3ms children/8ms collector share
the original deadline; they do not receive a new8ms grant. The next change
alternates which diagnostic source goes first while preserving ordinary AIM
publication first, the250ms diagnostic cadence, single owner and all existing
private proof/deadline gates. It must not grant input or claim live follow.
Source publication must also precede unrelated JSON formatting, and retain
its final original-deadline/current check. No unmodified resampling is planned.

The clean package `D:/CodexWork/releases/wt-product-20261218-54d4c74` passed
embedded clean identity and Observe/Group CheckOnly (zero known owners,
device_opened=false). ZIP SHA256
`1ed765b9033300b5183979cd50caec7f65dc363f4aa70ed0930321e2daa71cb5`;
EXE SHA256 `8ab7f678097df8f30a2ef57f490195f5efe6904fd3d0c322a5d20d78a4d2f943`.
Raw sessions and identifiers stay private. M1 recorded632 attempts and zero
cooldown events; no new spike or follow-response acceptance follows.
