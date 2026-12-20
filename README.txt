Terraform Architects - Design and Construction Management (Version 1)

Buksan ang index.html sa browser.
Sign in as Admin with the Admin account set up in Supabase. Staff are registered by the admin in Administration > Users with a name and password; they choose their own password at first sign in.

Ang logo ay nakalagay na rin sa loob ng index.html.
Ang assets/terraform-logo.png ay kopya lang para magamit sa ibang lugar.
Ang datos ay nasa Supabase na (online, shared ng lahat ng users).

Ang assets/icon-*.png ay ang app icon (192/512 para sa Home Screen, 180 para sa iPhone). Ang favicon at apple-touch-icon ay nakalagay na rin sa loob ng index.html.

Version 5.3: may babala na kapag hindi na-save ang datos (puno o bawal ang storage ng browser). May manifest.json at sw.js na rin para sa Add to Home Screen at offline use. Gumagana lang ang offline kapag binuksan ang app mula sa web address (https), hindi kapag direktang file lang. Kapag naglabas ng bagong bersyon, palitan ang CACHE sa sw.js.

Version 5.4: pinalitan ang pangalan ng system, ngayon ay Design and Construction Management.

Version 5.5: ang screen ay hindi na tumatalon sa taas o nawawalan ng cursor kapag may binago sa isang field. May button na sa header (araw/buwan) para palitan ang light at dark. Nilinis din ang CSS at gumagana na ang "reduce motion" setting ng device. Laging light ang simula; dark lang kapag in-on ng user ang switch.


Version 6.0: konektado na sa Supabase. Online login (Supabase Auth), shared na datos para sa lahat ng users, audit log sa database, at ang mga file (contracts, site uploads) ay nasa Supabase Storage. Sa Administration > Backup, may "Move old data online" para ilipat ang lumang datos ng browser. Palitan ang CACHE sa sw.js kapag may bagong bersyon.


Version 6.1: tinanggal ang Foreman role. Admin at Staff na lang. May nickname na ang staff (pinipili nila pag unang sign in; makikita ng admin sa Users). Ang staff na ang nag-a-upload ng Site Uploads (photos, videos, documents) at ang admin ay nakikita lahat ng uploads sa Admin home (Staff uploads) at sa Site Uploads. Ang "Assigned to" (Tasks, Back Jobs, Studies, Design scope) ay admin lang ang nakakapaglagay at nakakapagpalit.

Version 6.2: tinanggal ang Daily Site Progress sa menu, sa Quick actions, at sa Project Overview. Nasa database pa rin ang lumang records at audit log nito.

Version 6.3: ang Staff at Admin sa Sign in ay may kanya-kanyang box at border.

Version 6.4: ang admin ay pwede nang maglagay at magpalit ng nickname ng staff sa Administration > Users (Nickname column, o sa Register user form).

Version 6.5: may Save button na sa Nickname column ng Users page.

Version 6.6: Audit Log - may Search, filter (Role, Person, Feature, Action, Project, From/To date), nakagrupo kada araw (pinakabago muna), at ang Edit ay ipinapakita lang ang nagbago (dating -> bago). May Show 50 more at Clear filters.

Version 6.7: ang mga bilang sa Home (Ongoing design projects, Overdue scopes, Requests, Leads) ay pwede nang pindutin para buksan ang listahan.

Version 6.7: ang apat na bilang sa Home (Ongoing design projects, Overdue scopes, Requests, Leads) ay nakabox na 2x2 ulit at hindi clickable, gaya ng dati.

Version 6.8: ang apat na bilang sa Home ay nakabox na 2x2 at clickable (bubukas ang Design Ongoing, Requests, o Leads).

Version 6.9: sa Design Ongoing (loob ng project) may button na Add standard plan list: Architectural, Structural, Electrical, Sanitary/Plumbing na may Sheet No. (A-01, A-02, S-01, S-02, E-01, E-02, P-01, P-02).

Version 7.0: ang Scope of work sa Design Ongoing ay pwedeng pumili sa listahan ng standard plans (lalabas habang nagtatype) o mag-type ng sariling plan. Awtomatikong lumalabas ang Sheet No. ng napiling standard plan.

Version 7.1: sa Home ng staff may My assignments: Tasks, Back jobs, Studies at Design scopes na naka-assign sa kanya (ayon sa nickname o pangalan niya), may Open button.

Version 7.5: bagong animated na front page (blueprint animation, gumagalaw na headline, ticker, feature cards na lumalabas habang nag-i-scroll) at modernong Sign in (split design, sliding Staff/Admin switch, floating labels, loading button). Pareho pa rin ang charcoal at white na theme, light at dark. Gumagana ang "reduce motion" setting ng device.

Version 7.6: dark na ang theme sa simula (sign in at pagkatapos mag-login). Kapag pinindot ng user ang araw/buwan na switch para mag-light, naaalala ito ng browser.


Version 7.7: bagong structure sa Construction (Admin): Construction Admin (Project 1-4) > loob ng project ang 8 folders: Expenses, Subcon, Tool / Equipment, Down Payment / Billing, Additional Works, Owner Supplied, Reimbursible Expenses, Note / Revision. Ang Expenses ay may pie chart (donut) at listahan ng % at halaga kada category. Ang Subcon ay may tabs (Paint, Electrical, Tiles, Modular, Doors, Windows at Add tab) na may total cost, remaining fund, contract link at billing table. Ang Tool / Equipment ay may auto sum. Ang Down Payment / Billing ay may total project cost, total billing, remaining billing at projected profit (8% ng total cost, pwedeng palitan). Bago rin: Elec / Water Application (Sta. Rosa, Q.C., Batangas, Calamba; Meralco at Manila Water), Supplier Contacts at City Hall. Admin lang ang nakakakita at nakakapag-edit. Palitan ang CACHE sa sw.js kapag may bagong bersyon.

Version 7.8: pinagaan ang front page. Tinanggal ang blur at ang mga animation na paulit-ulit (gumagalaw na grid, umiikot na ilaw, kumikislap na button at titulo). Nanatili ang isang beses na intro animation at ang tumatakbong ticker. Mas magaan ito sa phone at sa baterya.

Version 1.0: ginawang Version 1.0 ang pangalan ng bersyon na nakikita sa front page at Sign in. Kasama ang lahat ng features at pagbabago mula sa mga naunang bersyon. Ang CACHE sa sw.js ay terraform-v1.0; palitan ito kapag may bagong bersyon.

Version 1.1: sa Construction Admin may button na "+ Add project" para makapagdagdag ng Project 5, 6 at iba pa (ilalagay ang pangalan). Pagkapindot ng project, lalabas ang 8 folders: Expenses, Subcon, Tool / Equipment, Down Payment / Billing, Additional Works, Owner Supplied, Reimbursible Expenses at Note / Revision. Sa loob ng project may Rename project at Delete project (ang huling idinagdag lang at kung wala pang records). Ang listahan ng mga idinagdag na project ay naka-save sa Supabase (collection "hj"). Ang CACHE sa sw.js ay terraform-v1.2.

Version 1.2: pwede nang i-rename at i-delete ang kahit anong project sa Construction Admin, kasama ang Project 1-4 (buksan ang project, Rename project / Delete project). Ang dinelete na lumang project ay nawawala lang sa listahan at nasa "Removed projects" na may Restore; hindi nabubura ang records nito. Ang huling idinagdag na project na walang records ay tuluyang nabubura. Ang mga pangalan at removed na project ay naka-save sa Supabase (collection "hn"). Ang CACHE sa sw.js ay terraform-v1.3.

Version 1.3: Subcon - may "+ Add tab" button na (kapareho ng + Add project), at pwede nang i-rename at i-delete ang kahit anong tab, pati Paint, Electrical, Tiles, Modular, Doors, Windows. Expenses - may mga category box (Management, Architectural / Finishing, Structural, atbp.) na may total bawat isa; pindutin ang isa para makita lang ang expenses ng category na iyon, at ang Add form ay susunod sa napili. Ang CACHE sa sw.js ay terraform-v1.4.

Version 1.4: Inayos ang Tool / Equipment: ang "Transfer to" ay (none) na ang simula (dati Project 1 ang lumalabas kahit walang nilipatan). Ang Summary (auto sum) ay may Total quantity, Transferred out, Transferred in at On site now kada tool. Hindi na naghahati sa dalawang linya ang malalaking halaga sa mga box sa phone. Mas maayos na ang itsura ng mga category box sa Expenses. Ang CACHE sa sw.js ay terraform-v1.5.

Version 1.5: tinanggal sa Construction (Admin) ang Contract & Variance, Budget Consumption, Income Tracker at Progress Billing. Ang Summary at Project Details ay cost na lang ang ipinapakita (total cost, expenses, labor, subcon, additional works, invoices). Ang Expenses ay "Where the spending goes" na rin para sa admin. Hindi binura ang dating datos sa Supabase. Ang CACHE sa sw.js ay terraform-v1.6.

Version 1.6: Additional Works - sa tabi ng Remarks ay may "Excel / Word file" na pwedeng i-attach (.xlsx, .xls, .docx, .doc, hanggang 25 MB) sa bawat row. Pindutin ang pangalan ng file para i-download, at may Remove button. Ang file ay nasa Supabase Storage (site-uploads). Ang CACHE sa sw.js ay terraform-v1.7.

Version 1.7: Owner Supplied, Reimbursible Expenses at Note / Revision ay may "Excel / Word file" na rin (kapareho ng Additional Works). Lahat ng apat na folder ay may Summary sa taas (Total amount, Items at Attached files; sa Note / Revision ay Notes, Revisions at Attached files), at ang Description ay malaking box na pwedeng i-edit at maraming linya. Sa Project page ay may bagong cards para sa total ng Additional works, Owner supplied at Reimbursible expenses. Ang CACHE sa sw.js ay terraform-v1.8.

Version 1.8: Project Details now has a Date turn over for each project (admin can set and change it). Additional Works, Owner Supplied, Reimbursible Expenses and Note / Revision keep their Excel / Word attachment, Summary and editable Description. Contract & Variance, Budget Consumption, Income Tracker and Progress Billing stay removed from Construction (Admin). CACHE in sw.js is terraform-v1.9.

Version 1.9: Elec / Water Application and City Hall now have city tabs with + Add tab (rename and delete too). Admin can add, rename and delete Utilities (Elec / Water) and Paper types (City Hall). New Daily Workflow & Announcements page: the admin posts announcements, daily workflow and assignments (to one staff or all staff, with project and due date); staff see their own, update the status, and see announcements and assigned work on their Home. CACHE in sw.js is terraform-v2.0.

Version 2.0: Administration > Users - the Register user form now has a Role choice (staff or admin; admin asks for confirmation). Reset password is on every row of the Users table. CACHE in sw.js is terraform-v2.1.
