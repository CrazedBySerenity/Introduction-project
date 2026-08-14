# Deployment

The repo I was given only had read access, so I couldn't create a branch on it directly. Rather than going back and asking for write access, I forked it to my own account and did all the work there instead — branch, commits, deployment — and opened the pull request from my fork back to the original repo. That's the standard way to contribute to a repo you don't have push rights to, and it meant I didn't have to wait on anyone to unblock me.

It also meant the deployment itself was pointed at my fork rather than the original repo, which is worth knowing if someone's trying to retrace these steps later — the live app is running off `Abduloyebode/demo-nextjs-app`, not the upstream one.

The detailed setup steps, deployment issues hit, and fixes are written up separately in [`Deployment-Technical-Notes.md`](./Deployment-Technical-Notes.md) in this same folder — that part was drafted with AI assistance and reviewed by me, so it's kept apart from this write-up.
