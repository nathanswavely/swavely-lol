# swavely.lol

The language of the hub at `swavely.lol`: the things it puts on show, the people it
knows, and how they get in. Each **Tool** keeps its own language in its own repo. This
file is a glossary, not a spec.

## Language

**Hub**:
The site at `swavely.lol` itself. Shows the **Shelf**, knows the **People**, and signs
them in when a Tool asks it to. Owns no tool's data.
_Avoid_: Portal (that is Swavely Creative's client site), dashboard, home

**Shelf**:
The front page of `swavely.lol`: every **Tool**, then every **Project**, as tiles, to anyone
who visits, signed in or not. The one page meant to be found by search.
_Avoid_: Homepage, launcher, app selector, directory

**Tool**:
A small app of Nathan's that does one job, on the **Shelf**, **Open**, **Invite-only** or
**Own sign-in**.
Most live at a path under `swavely.lol`, each in its own repo and Worker; some live on
their own domain (Jump Back In at `jumpbackin.show`) and their tile leads there. The
family gift exchange is the first that lives here.
_Avoid_: App (client-ops uses App for the whole of `swavely.lol`), module, plugin

**Project**:
Something bigger than a **Tool**, with its own domain and users beyond family and
friends: Showliner, Lancaster Patchwork, quilt.host. Its tile always links out; the Hub
holds nothing of it.
_Avoid_: Product, app, client work (that is Swavely Creative's)

**Open**:
A **Tool** anyone can use without signing in. Indexed like the Shelf.
_Avoid_: Public (everything on the Shelf is public to look at), free

**Invite-only**:
A **Tool** only **People** can use. Its tile is on the Shelf for everyone, with a lock;
signing in happens when someone opens it, never before. Never indexed. Such a Tool may
still give its People a link others can use without signing in (MoveLink's Move link);
whoever opens it is not thereby a Person.
_Avoid_: Private, members-only, locked

**Own sign-in**:
A **Tool** anyone can use by signing in with that Tool's own accounts (SlopChop: GitHub).
Those who do are not **People**: the Hub knows nothing of them and a **Hub Admin** cannot see or
remove them. The one kind of Tool that may charge. Indexed like **Open** (ADR-0006).
_Avoid_: Public, paid, SaaS, customer accounts

**Person**:
Someone the **Hub** knows: a name, and usually an email address. With an email they can
sign in, which they need only for **Invite-only** Tools. Without one they cannot, and are **Managed**. A Person is never deleted for
sitting something out; each Tool decides who takes part in what. When a Person is
**Removed**, it is from every Tool too.
_Avoid_: User, member (the Portal's word), account

**Removed**:
Said of a **Person** a **Hub Admin** has taken off swavely.lol, usually because they asked.
The Hub forgets them, keeping only their bare id on a list every Tool reads, and each
Tool deletes what that Person added (ADR-0003). Not the same as leaving a Group or
sitting a year out, which are a Tool's business.
_Avoid_: Deleted, deactivated, archived

**Hub Admin**:
A Person who sees every Person and every **Tool's** settings, and who alone may hand
out a Tool's own powers (in the gift exchange, starting a Group). Not a way round a
Tool's secrets: what a Tool keeps from its own users (who drew whom) it keeps from the
Hub Admin too. Nathan, named in
configuration so he cannot lock himself out. There is no sign-up page: a Person exists
because a Hub Admin or a Tool's organizer added them, or because they **Joined**.
_Avoid_: Owner, superuser, Admin unqualified (each Tool has its own organizers)

**Joined**:
Said of a **Person** who made themselves one, from a link a **Tool** gave them, not from
the Hub: a Helper on a MoveLink Move, say. Credited to whoever handed out the link, with
where they came from (ADR-0005). Nobody can join without such a link.
_Avoid_: Signed up, registered, self-serve

**Managed**:
Said of a **Person** with no sign-in of their own, a child or a grandparent, whom one or
more other People act for. Whoever manages them does in each Tool what that Person
would do themselves.
_Avoid_: Dependent, child account, sub-user
