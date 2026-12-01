# Backups That Survive a Ransomware Attack

The IT manager of a mid-sized manufacturer is called in at two in the morning. Every server is displaying the same message, the production schedule is gone, and the accounting system will not start. She is not panicking yet, because the company has backups. They run every night, the console has shown green checkmarks for years, and the storage appliance is right there in the server room. Then she logs into the backup console and finds that the appliance has been wiped, the backup jobs deleted, and the retention settings set to zero. The attackers had been inside the network for nearly two weeks. They found the backups first.

This is the pattern that has made ransomware so damaging. Early ransomware was largely opportunistic, encrypting whatever it landed on, and a decent backup was a reliable answer. Modern ransomware operations are run by people who spend days or weeks inside a victim's network before triggering encryption, and one of their priorities during that time is to make recovery impossible. A backup that the attacker can reach is a backup the attacker can destroy. Building backups that survive this requires thinking about them not as an administrative chore but as a security system with an adversary.

## Sync Is Not Backup

The first misunderstanding to clear away is common in homes and small businesses: that a file synchronization service is a backup. Synchronization keeps copies of files identical across devices. That is exactly the wrong behavior when files are being encrypted, because the encrypted versions synchronize faithfully to every other copy. Deletions synchronize too.

Many synchronization and cloud storage services do keep version histories, allowing files to be rolled back to an earlier state, and these can be genuinely useful in a ransomware recovery. But version history is a feature of the service, often with limited retention, and it is only as safe as the account that controls it. A real backup is an independent copy, taken at a point in time, that cannot be altered by changes to the original.

The same caution applies to redundancy inside a server. Mirrored disks protect against a disk failing. They do nothing against an attacker or a program that writes garbage to both disks at once, because both disks dutifully record the same garbage.

## The Old Rule and Its Update

Backup practitioners have long used a mnemonic usually called the 3-2-1 rule: keep at least three copies of important data, on at least two different types of storage, with at least one copy off site. The rule was designed around failures such as disk crashes, fires, floods, and accidental deletion, and it remains good advice. Three copies make it unlikely that all fail at once. Two media types protect against a flaw specific to one technology. An off-site copy survives the building burning down.

Ransomware adds a requirement that the original rule did not emphasize: at least one copy must be beyond the attacker's reach even if the attacker controls the entire network and holds administrator credentials. Practitioners often extend the mnemonic accordingly, adding that one copy should be offline or immutable, and that backups should be verified so that there are no errors when restoring. The precise numbers matter less than the principle. A backup that shares fate with the production systems is not truly separate.

## Ways to Put a Copy Out of Reach

There are a few broad ways to make a backup copy resistant to an attacker who has taken over the network.

The oldest is physical disconnection. Tapes or removable drives that are written and then physically removed and stored elsewhere cannot be reached over a network at all. This approach is slow and labor-intensive, and it depends on people following the rotation reliably, but it offers a very clean guarantee. Tape has had a quiet revival in some organizations for exactly this reason.

The second is immutability. Many backup systems and cloud object storage services can be configured so that data written to them cannot be modified or deleted until a retention period has passed, even by an administrator. In the strongest modes, not even the storage provider's own support staff can shorten the retention once it is set. An attacker who steals the backup administrator's password can see the backups but cannot destroy them. Immutability needs care in configuration, because a mode that allows privileged users to override it offers much weaker protection than one that does not.

The third is separation of control. Even when backups are reachable over a network, they can be managed through a separate identity system, with different credentials, multi-factor authentication, and administrators who are not the same people who run the production domain. If the production environment is fully compromised, the attacker still holds no keys to the backup environment. A common and serious mistake is to join backup servers to the same directory as everything else, so that a domain administrator account, the very thing attackers seek most, also controls the backups.

Many organizations combine all three: an immutable copy in cloud storage under separate accounts, plus a periodic offline copy for the most critical data.

## Deciding What Matters

Backing up everything with equal care is expensive and often unnecessary. Good backup planning starts by asking what the organization actually needs to function and how quickly.

Two measures guide these decisions. The recovery point objective is how much data, measured in time, the organization can afford to lose: if backups run nightly, up to a day of work may be gone. The recovery time objective is how long the organization can afford to be down while restoring. A small office might tolerate a day of lost email and two days of downtime. A hospital's patient records system or a factory's production control may need much tighter numbers, which in turn require more frequent backups and faster restoration methods.

It also matters to back up the things that are easy to forget. Identity systems, such as the directory that controls who can log in to everything, are often the first thing that must be restored and the hardest to rebuild from scratch. Configuration for network equipment, firewall rules, encryption keys, licensing information, and the documentation describing how systems fit together all belong in the plan. Restoring a database is little help if nobody can remember how the application server that reads it was configured.

Cloud services deserve their own scrutiny. Many organizations assume that data stored in a software-as-a-service product is backed up by the provider. Often the provider protects against its own infrastructure failures but not against a customer's account being compromised and its data deleted or encrypted through legitimate interfaces. Separate backups of critical cloud data are frequently worth having.

## Restoring Is the Real Test

Backups that have never been restored are a hypothesis. Practitioners repeat this so often because it is so frequently ignored. Jobs report success while silently skipping files. Encryption keys for the backups themselves are stored only on the systems being backed up. Restoration speeds turn out to be far slower than anyone assumed, so a recovery expected to take hours takes weeks. The only way to discover these problems before they matter is to restore regularly, ideally full systems rather than individual files, and to time the process.

Ransomware recovery adds a further complication: restoring from a backup that contains the attacker's foothold. Because modern intrusions often begin weeks before encryption, backups taken during that window may include malicious accounts, scheduled tasks, or implanted software. Restoring them faithfully reinstalls the attacker. Recovery therefore needs to be paired with investigation, to understand when the intrusion began and what was changed, and often with rebuilding critical systems from clean installation media and then restoring only data, rather than whole machine images.

Retention length matters for the same reason. If the only backups kept are from the past week and the attacker has been present for three, every backup is contaminated. Longer retention, at least for periodic snapshots, gives a recovery team the option of going back to a point before the intrusion.

## The Rest of Resilience

Backups are the foundation of ransomware resilience, but not the whole of it. Because many ransomware groups now steal data before encrypting it and threaten to publish it, backups restore operations but do not prevent the exposure. Reducing how much sensitive data is kept, encrypting it at rest, and detecting large unusual data transfers all help with that second threat.

An incident response plan, written and rehearsed before it is needed, makes an enormous difference in the first chaotic hours. Who decides whether to disconnect systems? Who contacts law enforcement, insurers, customers, and regulators? Where are the phone numbers kept, given that the email system may be down? What order should systems be restored in, given that some depend on others? Organizations that have walked through these questions in a calm tabletop exercise tend to make much better decisions under pressure than those inventing answers at two in the morning.

The manufacturer's IT manager eventually recovered, but only partly. An older copy of the most important database had been sent to a cloud storage account months earlier for an unrelated migration, and nobody had deleted it. It was not part of any plan; it simply happened to be somewhere the attackers did not look. A month later, the company had immutable backups under separate credentials, a quarterly restore test, and a printed recovery runbook in a drawer. Resilience, in the end, is not having a backup. It is knowing, from having tried it, that you can come back.
