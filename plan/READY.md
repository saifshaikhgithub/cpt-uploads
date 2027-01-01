# 1 Jan run: all three are on YouTube (diamond o6B5af4ZzaA, gy_pluto GW5DYmcVOHw, gy_sun OFnSUQY_sEY)
# 31 Dec run: all three are on YouTube (core NoMT2FdXzB4, gy_moon IQ3B-fnBmTM, gy_uranus mL5-Q-u8JbM)
# Views and retention are free to read in YouTube Studio through the built-in browser: studio.youtube.com/video/<id>/analytics (signed in as the channel)
# From 6 Jan: one trailer, one comparison (needs Laura's voice first: drop, light, aster, spin, ...), one narrated a day
# WORKSPACE WAS RESET in the night to 1 Jan: everything drawn but not uploaded was lost. cpt-studio/setup.sh rebuilds the working folders. So from now on: draw, push3.sh, vidiq_video_upload and draft straight away.
# Drafts ready (publish with vidiq_social_post_publish on the upload day, 13:40 IST)
- betel: postId e627471d-9742-47da-b369-07a8f1709488 revision 4c086675 (upload 2 Jan, live 3 Jan 13:00)
- gy_hole: postId 6b2fd7cb-d6ff-43d5-a5c9-956a56dcb048 revision 86023f5f (upload 2 Jan, live 3 Jan 19:00)
- gy_mars: postId e72aaf02-7b0c-47c1-9249-40ae28ec1874 revision e8e9b93c (upload 2 Jan, live 3 Jan 21:30)
- flare: postId 0009f122-8c8f-4b87-908a-aa5955bc1282 revision 9e5eb750 (upload 3 Jan, live 4 Jan 13:00)
- gy_apophis: postId 1b05b3ae-12b4-4ea2-b35b-6bf8e0a80024 revision e10fc655 (upload 3 Jan, live 4 Jan 19:00)
- gy_saturn: postId 6992cf62-9bf2-42eb-bdb9-d1288bbcea2e revision fbbe9ca9 (upload 3 Jan, live 4 Jan 21:30)
- spaghetti: postId 86bca63d-2123-4139-a9b8-63abc269fd2e revision c25bba28 (upload 4 Jan, live 5 Jan 13:00)
- gy_jupiter: postId 8e5649bc-59b9-41f9-adb4-3d006a116aa7 revision 19a72611 (upload 4 Jan, live 5 Jan 19:00)
- gy_venus: postId 94846d57-f116-47e9-ac41-d3de1d0e58cb revision 9a7823d0 (upload 4 Jan, live 5 Jan 21:30)
- vacuum: postId 28c2727f-f8f5-48e9-9e2b-b7e37c6dda6b revision d15c3ca1 (upload 5 Jan, live 6 Jan 13:00)
- trappist: postId 8d50e312-b62a-4321-b8fd-be6b7c3686ef revision a32ea5c7 (upload 6 Jan, live 7 Jan 13:00)
# To redraw after the reset (one of each a day is needed from the 5 Jan upload on):
- trailers, free, about 35 min each with both cores: names into tr/queue.txt and tr/queuex.txt, start work4.sh twice, kill it when done. nomagnet merger snowball glass magnetar hexagon star710 hyperstar. All their voices are already made again in tr/vo.
- narrated, Laura's old lines are gone too, 14 credits each for the whole text (750 to 860 characters): io cliff rings mercury atlas neutrino venus rogue attractor europa kelt cold sunbh. Order by plan json. The extra lines of cliff, rings, mercury are in vidIQ job_9352910a-97d3-4245-9e0b-ff3c121c685b.
- comparisons (v4, mk4.py/mk5.py then narr.py), 14 credits each: drop light aster spin hot sand shrink theia between zoom sunsets plane sundeath music. Lines are written for light, aster, sand, theia, zoom (v4/narr.json); drop, spin, hot and the rest still need lines. If drop is not ready by 5 Jan, swap it with light.
- credits: about 380 needed for all, 100 left after tonight's six funny ones plus 20 a day is enough, but only just. Claim every morning.
# Funny series: all ten are drawn and stored (drafts above). More episodes: write S[...] in gy/scripts.py, ep/<name>/ep.js + snd.py, then voice, vo.py, tl.py, snd.py, cap.py, sheet.sh, full.sh, done.sh <ep> <uploadDay>. Look at the numbers of the first four before making more.
# NEXT (2 Jan run, after publishing betel, gy_hole, gy_mars): claim the 20 daily credits (balance was 97 on 1 Jan 23:55). Voice and draw drop + io for the 5 Jan upload, then light + cliff. In the same voice job as the first comparison also make the two ending lines again (v3/mk.py END and SUBT, they were lost): they belong in v3/s/drive/vo/08.wav and v3/s/titan/vo/07.wav.
#   drop: lines are in v4/narr.json, their times in v4/narr.py TIMES.
# push3.sh <uploadDay> [id,id] puts that day's files on GitHub and prints the links for vidiq_video_upload.
# Afterwards: mark the rows in plan/SCHEDULE.md as [Uploaded](link), project doc, savegit.sh
