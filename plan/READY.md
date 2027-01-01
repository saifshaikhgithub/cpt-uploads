# 31 Dec run: all three are on YouTube (core NoMT2FdXzB4, gy_moon IQ3B-fnBmTM, gy_uranus mL5-Q-u8JbM)
# Views and retention are free to read in YouTube Studio through the built-in browser: studio.youtube.com/video/<id>/analytics (signed in as the channel)
# From 6 Jan: one trailer, one comparison (needs Laura's voice first: drop, light, aster, spin, ...), one narrated a day
# WORKSPACE WAS RESET in the night to 1 Jan: everything drawn but not uploaded was lost. cpt-studio/setup.sh rebuilds the working folders. So from now on: draw, push3.sh, vidiq_video_upload and draft straight away.
# Drafts ready (publish with vidiq_social_post_publish on the upload day, 13:40 IST)
- diamond: postId 2d2e595e-ae50-4ad4-9992-9531a1f454b0 revision ff830a69 (upload 1 Jan, live 2 Jan 13:00)
- gy_pluto: postId 7ec38096-5841-4fa8-8662-aa4873a1f5c6 revision dd8ed6cb (upload 1 Jan, live 2 Jan 19:00)
- gy_sun: postId cf515d1e-5db6-4823-a0b6-f4e75965782f revision 58a382e8 (upload 1 Jan, live 2 Jan 21:30)
- betel: postId e627471d-9742-47da-b369-07a8f1709488 revision 4c086675 (upload 2 Jan, live 3 Jan 13:00)
- flare: postId 0009f122-8c8f-4b87-908a-aa5955bc1282 revision 9e5eb750 (upload 3 Jan, live 4 Jan 13:00)
- spaghetti: postId 86bca63d-2123-4139-a9b8-63abc269fd2e revision c25bba28 (upload 4 Jan, live 5 Jan 13:00)
# To redraw after the reset (one of each a day is needed from the 5 Jan upload on):
- trailers, free, about 35 min each with both cores: names into tr/queue.txt and tr/queuex.txt, start work4.sh twice, kill it when done. vacuum trappist nomagnet merger snowball glass magnetar hexagon star710 hyperstar. All their voices are already made again in tr/vo.
- narrated, Laura's old lines are gone too, 14 credits each for the whole text (750 to 860 characters): io cliff rings mercury atlas neutrino venus rogue attractor europa kelt cold sunbh. Order by plan json. The extra lines of cliff, rings, mercury are in vidIQ job_9352910a-97d3-4245-9e0b-ff3c121c685b.
- comparisons (v4, mk4.py/mk5.py then narr.py), 14 credits each: drop light aster spin hot sand shrink theia between zoom sunsets plane sundeath music.
- credits: about 380 needed for all, 100 left after tonight's six funny ones plus 20 a day is enough, but only just. Claim every morning.
# Funny series (cpt-studio/gy, working copy /home/claude/gy). How to finish one: claim credits, vidiq_voiceover_generate with the dialogue of scripts.py (maxCredits = its characters / 100 rounded up),
#   vo.py <ep> <url> (put the start of each turn from the job result in vo/<ep>/turns.json first), tl.py, snd.py, cap.py, sheet.sh, full.sh <ep> (about 35 min with nothing else running), look at frames, push3.sh <day> gy_<ep>, vidiq_video_upload, draft.
#   Voices: pluto and sun done. 1 Jan after 20:43 the other six (150 credits): hole, mars, apophis, saturn, jupiter, venus.
# push3.sh <uploadDay> [id,id] puts that day's files on GitHub and prints the links for vidiq_video_upload.
# Voice for the older ones: cliff, rings, mercury done. Next: atlas+neutrino+rogue+attractor is 1,002 characters, 2 over one 14-credit job, so leave one line for later. Then sunbh, europa, kelt, cold.
# Afterwards: mark the rows in plan/SCHEDULE.md as [Uploaded](link), project doc, savegit.sh
