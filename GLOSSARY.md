# FollowAlong

Learning a coding course by following the instructor step by step, without ever leaving the place where you write and run code.

## Language

**Course**:
A downloaded folder of Lessons.
_Avoid_: Bootcamp, class, tutorial

**Courses root**:
A folder the learner names as holding their Courses, possibly nested inside category folders.
_Avoid_: Library, collection

**Lesson**:
One video inside a Course.
_Avoid_: Episode, clip, lecture

**Course picker**:
The quick pick behind _Open Course…_ (`Ctrl+'` `C`) that lists the Courses found under the Courses roots, so the learner can open one by typing, add a Courses root, or _Browse…_ folders (the **Folder browser**). It opens at once from the **Course list cache**, shows a busy indicator while it rescans, and has a _Refresh_ button that rescans straight away.
_Avoid_: Course list, library view

**Course hand-off**:
The short-lived note, in this machine's global storage, with which _Open in new window_ tells the new, empty window which Course to open: the Course folder and the time it was written. The new window takes it once, within 30 seconds; an older note is ignored. It is not the Course remembered for a workspace.
_Avoid_: Pending Course, launch note

**Folder browser**:
The list behind _Browse…_ in the Course picker, shown inside the same quick pick. It walks folders from the Courses roots (or the drives or home folder when there is no root), with a way back up. A folder that holds videos can be opened as a Course; picking a video opens its folder as the Course and plays that video.
_Avoid_: File explorer, folder dialog, tree

**Course list cache**:
The Courses the last scan of the Courses roots found, kept on this machine (not in any Course folder) so the Course picker can open from it before the rescan is done. It is used only for the same Courses roots, and a copy that cannot be read is ignored.
_Avoid_: Course data, library index, scan results

**Lesson length cache**:
The length read from each Lesson's file for the Courses opened most recently (50 at most), kept on this machine (not in any Course folder) so the Lesson picker shows lengths at once and an unchanged file is not read again. Each length is kept with the file's size and last change, and is not used once the file changes; a Lesson whose file has no length is kept as read, with none. A copy that cannot be read is ignored. It is filled by the length job, which reads the open Course's Lessons in the background, one at a time, from when the Course opens until another Course opens or the window closes (ADR 0109).
_Avoid_: Duration cache, probe cache, metadata

**Section**:
A named group of Lessons within a Course, in the order the Course presents them.
_Avoid_: Module, chapter, part

**Lesson picker**:
The quick pick that lists the open Course's Lessons grouped by Section, so the learner can jump to any Lesson by typing. Each item shows the Lesson's state (✓/◐/○), its Section and its length when known (from Progress, or read from the file, ADR 0109), or for one in progress its saved position and length, as the Lesson tree does; an unknown length shows nothing; a _Start from beginning_ button on the item plays that Lesson from 0:00.
_Avoid_: Lesson search, jump list

**Course order**:
The order the Course presents its Lessons in: a folder's own Lessons first, then its Sections, each in natural order. The next and previous Lesson, and the Lesson tree, follow it. It stops at the first and the last Lesson and does not wrap.
_Avoid_: Playlist order, queue

**Next overlay**:
The "Next: <title>" button the player shows over the last frame when a Lesson ends and another follows. Clicking it loads that Lesson; nothing moves on without the click. The last Lesson of a Course has none.
_Avoid_: Autoplay next, up next, end card

**Lesson tree**:
The FollowAlong view in the activity bar: the open Course's Sections and Lessons in Course order, each Lesson with its state (✓ done, ◐ in progress, ○ not started) and its length when known (`40:05`, from Progress or read from the file, ADR 0109), or for one in progress its position and length (`12:30 / 40:05`; just the position while the length is unknown), by the same rule as the Lesson picker; an unknown length shows nothing; each Section with its done/total (`3/12`); and the Course's done/total and percent (`27/140 · 19%`) beside the Course's name at the top. The Lesson the learner is on is highlighted and revealed.
_Avoid_: Course library view, outline, playlist

**Wrapper folder**:
A folder that holds no Lessons of its own and only one other folder with Lessons. Inside a Course it is not shown as a Section: its content is shown in its place. Around a Course it gives the Course its name, the outermost wrapper winning.
_Avoid_: Container folder, parent folder

**Category folder**:
A folder under a Courses root that groups several Courses and is not one itself. Its path is shown beside each Course in the Course picker, and typing matches it.
_Avoid_: Genre, topic folder, group

**Known Course**:
A folder that holds FollowAlong's own `.followalong` folder, or is one of the Recent Courses, and has a Lesson somewhere below it: it counts as a Course even when its Lessons are only in subfolders.
_Avoid_: Opened Course, tracked Course

**Recent Courses**:
The Courses the learner opened last (5 at most, newest first), kept on this machine and listed first in the Course picker. The Course open in this window is tagged _(open)_. One whose folder has moved shows as _missing_, with _Locate…_ to point it at its new folder and _Remove_ to drop it.
_Avoid_: History, favourites, last opened

**Hidden Course**:
A folder the learner hid from the Course picker with _Hide_ because it is not a real Course (a stray `images` folder holding one video). Kept in a hidden-Course list on this machine, so it stays hidden across rescans and restarts. Hiding only changes what the picker lists, never the folder; _FollowAlong: Unhide a Course…_ gives one back.
_Avoid_: Ignored Course, excluded folder, deleted Course

**Title list**:
A `.txt` file in the Course folder (or a wrapper folder around its Lessons) with one line per Lesson, giving the instructor's real Lesson titles in Lesson order.
_Avoid_: Index, table of contents, names file

**Progress**:
How far the learner has got through a Course: each Lesson is not started, in progress (with the position they left it at), or done. A Lesson is in progress after 10 s of play, and done when its playhead reaches the last 5 % or the end. Done stays until the learner un-marks it, and a done Lesson saved in its last 5 % starts again at 0:00.
_Avoid_: History, completion

**Progress line**:
The second line of a Course in the Course picker that has Progress: `27/140 · 19% · last: <Lesson title>` (Lessons done of all Lessons, percent rounded down as in the Lesson tree, and the title of the Lesson played last). A Course nobody played, or whose Progress was reset, has none; a last Lesson that is unknown or reset leaves out `last:`.
_Avoid_: Status line, summary

**Reset**:
To take away a Lesson's done mark and saved position, so it reads as never played. Offered for a Section's Lessons (_Reset Section_) and for the whole Course (_Reset Course progress_, after a confirmation; the Course then reopens on its first Lesson). It never touches Resources or prepared sound. _Mark all done_ on a Section is its counterpart for that Section: every Lesson in it is marked done, each keeping its saved position. For one Lesson, _Mark done_ and _Mark not done_ (the tree's Lesson menu) and the `Ctrl+'` `D` toggle (which does one or the other, by the Lesson's state) work on one Lesson: "not done" is a reset of that Lesson.
_Avoid_: Clear, wipe, restart

**Resource**:
A file or link the learner attaches to a Lesson or a Course, to keep beside it while following along. It is a reference to the file, never a copy.
_Avoid_: Material, attachment

**URL Resource**:
A Resource that is the address of a web page (`http` or `https` only), attached with “URL…” next to “File…”. It opens in Simple Browser beside the code. It has no file, so it is never missing and cannot be relinked; it can be detached.
_Avoid_: Link, bookmark

**Course Resource**:
A Resource attached to the whole Course, such as a cheat sheet, with the "+" on the Course node at the top of the Lesson tree. It shows above the Sections and opens like a Lesson's Resource.
_Avoid_: Global Resource, shared Resource

**Detach**:
To take a Resource off a Lesson or a Course. Only the reference goes; the file stays where it is.
_Avoid_: Delete, remove

**Missing Resource**:
A Resource whose file is no longer where it points, because the learner moved, renamed or deleted it. It shows dimmed in the tree until it is relinked or detached.
_Avoid_: Broken link, dead Resource

**Relink**:
To point a Resource at another file, keeping it where it is in its Lesson. Offered on a missing Resource.
_Avoid_: Re-attach, repair

**Resource tab**:
The tab a Resource opens in, beside the code and never in the player's group, so the video stays in sight. The kind of tab follows the file's type: the editor for text and code, VS Code's image preview for images, a FollowAlong preview for HTML and Markdown, the FollowAlong PDF viewer for PDFs, and Simple Browser for a URL Resource.
_Avoid_: Attachment view, Resource panel

**Course data**:
What FollowAlong keeps about a Course for itself (its Progress, its Resources, prepared sound), stored with the Course and never mixed into the Course's own files.
_Avoid_: Metadata, cache, settings

**Audio sidecar**:
An MP4 Lesson's sound, converted to MP3 and kept in Course data, that plays beside the video because VS Code cannot play the Lesson's own sound. The video leads, and the sidecar follows its play, pause, seeks, stalls and speed: while the picture waits for data, the sound waits with it.
_Avoid_: Soundtrack, audio copy

**Sound ahead**:
The Audio sidecars FollowAlong prepares in the background for the next 3 Lessons in Course order once the opened Lesson's own is ready, one at a time and at low process priority, so moving on is instant. Opening another Lesson puts it first and stops what is no longer needed. A sound that fails ahead shows the learner nothing: the Lesson tries again when it is opened.
_Avoid_: Prefetch, preload, pre-conversion

**Audio cache**:
All the Audio sidecars on this machine, of every Course, wherever Course data keeps them. It is kept under the **Audio cache limit** by deleting the sound of the Lessons opened longest ago first, and _Clear audio cache_ empties it, except for the sound of the Lesson that is loaded.
_Avoid_: Sound cache, converted audio

**Audio cache limit**:
How much disk space the Audio cache may take: 5 GB until the learner changes the `followalong.audioCacheLimit` setting. The sound of the loaded Lesson and of the Lessons being prepared ahead never counts as deletable, so the cache can stay above a very small limit.
_Avoid_: Quota, disk limit

**Bundled ffmpeg**:
The minimal LGPL ffmpeg that comes inside the Windows x64 `.vsix`, and makes the Audio sidecar of an MP4 Lesson with nothing for the learner to install. It is used unless the learner's own `followalong.ffmpegPath` names another; where there is none (Linux and macOS), ffmpeg on PATH is.
_Avoid_: Embedded ffmpeg, default ffmpeg, ffmpeg binary

**Sound notice**:
The words over the first frame of an MP4 Lesson that waits for its Audio sidecar: "Preparing sound… N%" while the sound is converted (the status bar says the same), or the error and the _Play without sound_ button when preparing failed. The Lesson starts by itself when the sound is ready, or when the learner presses play if that is later.
_Avoid_: Loading screen, spinner, splash

**Play without sound**:
The button on the error of a failed Sound notice. It plays the picture alone, and nothing else plays the Lesson until it is pressed, so the learner is never stuck and never left with a silent Lesson they did not choose.
_Avoid_: Skip sound, mute, continue anyway

**Practice area**:
Where the learner types and runs code while following a Lesson.
_Avoid_: Sandbox, playground, workspace

**Follow-along loop**:
The repeated cycle of watch → pause → type → run → rewind that the learner performs throughout a Lesson.
_Avoid_: Workflow, session

**Step**:
One keypress that moves the playhead back or forward by a fixed number of seconds: the short step (5 s by default) or the long step (30 s by default). Both sizes are settings.
_Avoid_: Skip, jump, scrub

**Rewind**:
The seconds the video jumps back when the learner resumes a paused Lesson by hand, so they rehear the last words (the `resumeRewind` setting, 0 by default). Automatic resumes never rewind.
_Avoid_: Replay, back-up

**Auto-pause**:
An opt-in mode in which the learner's typing in the active editor pauses a playing Lesson; the play/pause status bar item shows a keyboard while it is on, and "Paused (typing)" while the pause it caused holds. Only the learner's own edits count: never cursor moves, other panels, or FollowAlong's own changes.
_Avoid_: Typing detection, smart pause, auto-stop

**Quiet period**:
The seconds with no edit after which Auto-pause, in its pause-and-resume mode, resumes a Lesson it paused (2 s by default); each edit starts it again. A resume after it never Rewinds.
_Avoid_: Idle timeout, debounce, typing delay

**Play-through**:
What follows when the learner plays a Lesson that Auto-pause paused: their typing no longer pauses it until the next pause of any kind.
_Avoid_: Override (in learner-facing text), force play

**Speed ladder**:
The fixed rungs the playback rate moves through, one keypress per rung: 0.75×, 1×, 1.25×, 1.5×, 2×. It stops at both ends.
_Avoid_: Speed slider, rate list

**One-press key**:
A FollowAlong key that is a single keypress, not a `Ctrl+'` chord: play/pause, and the short step back and forward. The integrated terminal sends it to the shell unless the learner has VS Code keep it. A chord works in the terminal as it is.
_Avoid_: Hotkey, shortcut, single key

**Loaded Lesson**:
The Lesson the player holds: it is set when the learner picks a Lesson or opens a Course, and gone when the learner closes the player. Controls that only make sense with a Lesson, such as the status bar items, show only while one is loaded.
_Avoid_: Active Lesson, current video

**Video spot**:
Where the player sits in the VS Code window: an editor group beside the code (the default), the bottom panel, the secondary sidebar, a Mini strip above the code, or the Floating window. The learner moves the video from one spot to another without losing its place.
_Avoid_: Location, dock, layout, position

**Mini strip**:
The Video spot that is a short editor group above the code. The learner resizes it with VS Code's own sash. It is the `miniStrip` value of `followalong.videoLocation`.
_Avoid_: Banner, header, top bar

**Floating window**:
The Video spot in a VS Code window of its own, compact and always on top, which the learner resizes with the OS window edges. Opt-in only, never the default: a click in it moves the focus out of the main window. Closing it closes the player.
_Avoid_: Popup, pop-out, detached player, picture-in-picture

**Collapsed video**:
The video hidden, with its place kept, by `Ctrl+'` `V`. The Lesson stays loaded at its position and play state; pressing the key again shows the video in the same Video spot with its time, speed and zoom. Different from closing the player, which forgets the spot.
_Avoid_: Minimise, hide the video (for the state), fold

**Zoom**:
Showing an area of the Lesson's picture enlarged to fill the player, so the learner can read the instructor's code. It belongs to the player, not to a Lesson: it stays while the Lesson plays and when the next one loads, until the learner resets it.
_Avoid_: Magnify, crop, close-up

**Pan**:
Moving what a zoomed picture shows to another part of it by dragging, without changing the zoom level. It never goes past the edges of the picture.
_Avoid_: Scroll, move, drag the video

**Focus change**:
Any moment the learner must move their attention or input focus out of the Practice area to control the Course. The thing FollowAlong exists to eliminate.
_Avoid_: Context switch, tab switch, window switch

**Focus return**:
Handing keyboard focus back to the editor or terminal the learner used last, once they finish an interaction with the player, so that controlling the Course with the mouse is not a Focus change.
_Avoid_: Focus restore, refocus
