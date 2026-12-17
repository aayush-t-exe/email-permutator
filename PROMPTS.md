# How this was built (Claude Code)

## 1. Research prompt
"Check whether AeroLeads already has a free email permutator. If not, which competitors rank with one?"

Result: aeroleads.com/tools has an Email Finder and an Email Verifier, but no permutator. lemlist and UpLead both have free permutator pages that rank in search.

## 2. Build prompt
"Build a free, single-file email permutator page. Inputs: first name, last name, company domain. Output: every common work-email pattern, most common first (first.last, flast, first...). Add Copy all and Download CSV. It must run fully in the browser with no tracking, work on a 320px phone, and clean up messy input (accents, 'https://www.' in the domain, a pasted email address)."

## 3. Test prompt
"Test the pattern logic: accented names, a domain pasted as a full URL, and a person with no last name."

Bug found and fixed: with no last name, it suggested a one-letter address ("r@acme.com"). Now it only suggests first@domain.

## How it fits AeroLeads
The permutator gives a list of guesses. The natural next step is "verify these with AeroLeads' Email Verifier", which is the signup moment.
