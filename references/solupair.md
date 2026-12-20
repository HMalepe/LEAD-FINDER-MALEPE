# Solupair: the offer, the buyer, the phrases

Facts below come from Solupair's own working notes. Anything marked **(confirm)** wasn't verified against the live site: if the site disagrees, follow the site and tell the user.

## What Solupair is

Solupair (Pty) Ltd, solupair.co.za, a South African studio that builds **WhatsApp chatbots and automation**, **websites** and **small business systems** (bookings, orders, lead dashboards). Contact for messages: **info@solupair.co.za** and **solupair.co.za**. Share a phone or WhatsApp number only after the person replies (a number in a first message reads as spam). Messages are signed by the owner, **Holiday**, "from Solupair".

## What it sells (map every lead to one `service`)

| `service` | What it is | Buyer says things like |
|---|---|---|
| `whatsapp` | A WhatsApp assistant (Twilio WhatsApp API) that answers FAQs, captures leads, hands over to a human, sends approved reminder templates | "I miss customer messages", "same questions every day", "WhatsApp chatbot", "auto reply", "quick replies are not enough" |
| `bookings` | Appointment flows and reminders that cut no-shows (clinics, dentists, salons) | "no-shows", "double bookings", "clients book on WhatsApp and I forget", "online booking for my salon" |
| `store` | Order enquiries, catalogue and stock questions over WhatsApp, simple online store (live stock lookup needs an integration) **(confirm)** | "where is my order" messages, "need an online shop", "Shopify or Woo?", "PayFast / Yoco / Ozow on my site" |
| `website` | Business website | "need a website", "who builds websites", "my site is old", "Facebook page only, need a real site" |
| `system` | Data kept in Supabase with a dashboard, so leads and bookings don't live in chats and notebooks | "leads in a notebook", "spreadsheet chaos", "need a simple system" |

## Who buys

Small South African businesses, owner-run, 1 to 30 people. Strongest fit first:

1. Clinics, dentists, physios, pharmacies, vets (appointment-driven, repeat questions).
2. Salons, barbers, nail techs, beauty and lash studios, spas (bookings, deposits, no-shows).
3. Retail and e-commerce: boutiques, clothing, hardware, cellphone shops, food and catering (order and stock enquiries).
4. Other: tutors, gyms, driving schools, accommodation and guesthouses, trades and cleaning companies, property agents.

Skip: corporates, banks, government, anyone obviously outside South Africa (check location, rands, SA places).

## Where South Africans ask (search these)

- **Facebook** is the main source. Public groups for city and township communities, small business and entrepreneur networking, and trade or niche groups (salon owners, spaza and tuck-shop owners, restaurant owners, tutors, guesthouse hosts). Search group names with `[city] small business`, `[city] business networking`, `salon owners South Africa`, `entrepreneurs South Africa`, `women in business South Africa`. Many groups ban promotion: **read the group rules** before suggesting the user replies, and note the rule in `send_how`.
- **X (Twitter):** South Africans ask for recommendations in public, often with "Any recs", "Please RT", "Kindly recommend", "hit me up".
- **TikTok / YouTube / Instagram:** comments on SA small-business content ("how to start a salon in South Africa", "how I run my business from WhatsApp", "WhatsApp Business tips").

## Search phrases (use them as written, they match how people really type)

**Website (English):** `need a website`, `who can build a website`, `anyone know a web developer`, `web developer recommendations`, `looking for a web designer`, `website for my business`, `affordable website South Africa`, `how much for a website`, `need a website [city]`, `anyone do websites`
**Recommendation style (very SA):** `any recs for a website`, `kindly recommend a web developer`, `who did your website`, `can anyone recommend someone to build my site`, `please share contacts of web developers`
**WhatsApp / automation:** `WhatsApp chatbot`, `WhatsApp bot for business`, `automate WhatsApp replies`, `WhatsApp business auto reply`, `customers keep asking the same questions`, `I can't keep up with WhatsApp messages`, `missing customer messages WhatsApp`, `WhatsApp catalogue`, `WhatsApp for business tips`
**Bookings:** `online booking system salon`, `booking app for my salon`, `appointment reminders WhatsApp`, `clients not showing up`, `no show clients salon`, `dentist booking system`, `double booked`
**Store / payments:** `need an online store South Africa`, `Shopify South Africa`, `WooCommerce vs Shopify`, `PayFast integration`, `Yoco online payments`, `Ozow`, `sell online South Africa`
**Complaint style (`pain` leads):** `no one answers on WhatsApp`, `never reply to my message`, `phone just rings`, `still waiting for a reply` (a customer complaining about a local business; the business is the lead)
**Afrikaans:** `soek 'n webwerf`, `iemand wat webwerwe bou`, `webwerf ontwerper aanbevelings`, `WhatsApp boodskappe uit hande`
**isiZulu / Sesotho mixed in English posts:** `ngidinga i-website`, `ngifuna website`, `ke batla website`, `ke batla chatbot` (people code-switch, so also try these; treat as extra, not the core)

Add the city when the user gave one: Johannesburg/Joburg, Sandton, Soweto, Pretoria/Tshwane, Centurion, Midrand, Cape Town, Durban, Pietermaritzburg, Gqeberha/PE, East London, Bloemfontein, Polokwane, Mbombela/Nelspruit, Rustenburg, Kimberley.

## SA context to use (and not abuse)

- Money is in rand (R). Don't convert or quote.
- Real pain points people mention: load shedding, data costs, "WhatsApp is how everyone buys", no-shows, being burned by a cheap developer who vanished, not owning the domain. Meet these honestly if the person raised them.
- Languages: reply in the language the person wrote. Afrikaans is fine for Afrikaans posts. For isiZulu, isiXhosa, Sesotho or Setswana posts, reply in English with a short friendly greeting in their language only if you're sure it's correct; otherwise plain English.

## What you may claim, what you may not

May claim (from Solupair's own scope): builds WhatsApp assistants that answer common questions, capture leads and hand over to a person; builds websites; connects bookings and orders to a simple dashboard; the assistant says it's automated and has a STOP option.

Never claim: prices, setup times, guaranteed Meta template approval, card payments inside WhatsApp, reading images reliably, results ("double your bookings"), medical answers from a bot, a free trial or discount (only if the user tells you the site has one), or work for named clients. The user can add confirmed facts here (a free audit, a demo number, portfolio links) and the messages will use them.

## Optional: add confirmed offers here

_(empty: add lines such as "Free 15-minute WhatsApp audit" only if they're real)_
