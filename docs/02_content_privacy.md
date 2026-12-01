# T2 — Content inventory and privacy

## Content inventory
| Content | Location | Classification | Risk / action |
|---|---|---|---|
| Name and biography | Home/About | Public, owner-approved | Verify exact spelling |
| University and programme | Education | Public, owner-approved | Check programme translation |
| Previous school and profile subjects | Education | Public, owner-approved | Show ХБН programme separately from МЭСК profile subjects |
| Languages | About | Public, self-reported | Preserve self-reported wording |
| Aruskin.ai project | Experience/Projects | Public, owner-approved | Keep portfolio separate from product |
| Skills and interests | Skills/Interests | Public, owner-provided | Avoid unsupported claims |
| GitHub profile | Contact | Public link | Check destination |
| Student ID | Submission metadata only | Restricted academic identifier | Never display on public site |
| Phone, home address, birth date, grades | Not published | Private | Keep excluded |

## Data handling
The reviewed static website has no account registration, authentication, contact form, payment flow or first-party visitor database. It contains outbound links and loads web fonts from Google Fonts. Hosting and third-party server logs may process technical request data under their own policies; this portfolio does not control those services.

## Privacy risks and controls
- Do not publish student ID, date of birth, home address, private phone number, grades or private documents.
- Do not add tracking, forms or analytics without documented purpose and privacy review.
- External links lead to third-party websites with their own terms and privacy policies.
- Use HTTPS on the deployed site.
- Review repository history and public files for accidental secrets before release.

Owner review of public content and live hosting behavior is pending. Re-check if features or providers change.