# Anti-CV LaTeX Template

This is a LaTeX template for creating an "Anti-CV" - a document that lists professional rejections, failures, and lessons learned rather than traditional accomplishments.

## Author

- Original CV Template: HowToTeX.com
- Anti-CV Adaptation: Stephen Fay
- GitHub: https://github.com/dcxSt/anti-cv

## What is an Anti-CV?

An Anti-CV is a refreshing take on the traditional curriculum vitae. Instead of listing accomplishments and successes, it documents:

- Professional rejections
- Things that didn't work out
- Lessons learned from failures
- Growth through mistakes

## Key Features

- **Heart-stab symbol (♥)**: Marks rejections and failures
- **Squiggly arrow (⇝)**: Indicates lessons learned and consequences
- Clean, professional layout
- Customizable sections for Education, Work Experience, Skills, and Achievements

## Usage

1. Compile with pdflatex or any LaTeX compiler that supports the required packages
2. Replace "Jane Doe" with your name and contact information
3. Fill in your own rejections and lessons learned
4. Customize sections as needed

## Required Packages

- babel
- inputenc
- microtype
- amsmath, amsfonts, amsthm
- graphicx
- xcolor
- geometry
- url
- tikz
- kpfonts
- sectsty
- hyperref

## Customization

- Update the `\NameEmailPhoneSiteGithub` command with your details
- Add or remove sections using `\NewPart{Section Name}`
- Use `\heartstab` to mark failures/rejections
- Use `\squigarr` to mark lessons learned
- Add skills with `\SkillsEntry{Skill}{Description}`

## Philosophy

This template embraces the idea that failures and rejections are valuable learning experiences. By documenting what didn't work, we can:

- Learn from our mistakes
- Show growth and resilience
- Normalize failure as part of the learning process
- Provide a more honest picture of our professional journey

## License

Feel free to use and distribute this template. Please keep the reference to the original sources.
