# Kindred Stars — Connection type selector

## Required options
The Match flow must ask which connection the user wants to explore, without assuming every relationship is romantic. Present four equal-priority selections.

| Display label | Internal value | Hero art | Descriptor |
|---|---|---|---|
| Lovers | love | home-love.jpg | Romantic relationships |
| Friends | friendship | home-friendship.jpg | Friendships and shared experiences |
| Family | family | home-family.jpg | Family relationships and understanding |
| Coworkers | work | home-work.jpg | Collaboration and working styles |

Use the matching 1920 × 1080 hero on the website when context is selected, and the matching 1080 × 1080 artwork on the app home and Match intro. Team artwork is a bonus for group chemistry, not a fifth required choice in the initial selector.

## Selection flow
1. Opening Home: show neutral brand heading "Discover how you connect" and a prominent "Explore a connection" action. Do not default to Love or label the product a dating app.
2. Match entry: ask "What kind of connection would you like to explore?" with four selectable tiles. Show concise descriptors. Selection must be explicit, not inferred from gender, age, name or relationship status.
3. Upon selection: update the current hero and show "Continue". Maintain visible selected state (gold outline + check or radio indicator, not color alone). Allow users to change the selection before submitting.
4. Collect the required two participant profiles using the existing Match inputs and consent flow. Persist the connection type with the match, not as a permanent property of either person. Passing connection_type to the existing interpretation layer controls the framing, not astronomical calculations. Keep scores and data labels tied to existing validated calculation logic; never generate invented chart details.
5. Match result: adapt neutral headings and prompts to context:
   - Lovers: Emotional connection; communication; shared values; relationship conversation.
   - Friends: Social rhythm; mutual support; shared interests; communication.
   - Family: Communication; different perspectives; mutual support; boundaries.
   - Coworkers: Collaboration; communication; planning and problem-solving preferences; discussion prompts. Do not present astrology or cardology as a valid way to make hiring, promotion, evaluations, compensation, or other high-impact employment decisions.
6. Maintain the previous first-match-free and purchase rules. Store the selected context for each saved match; allow a new match to select a new context. Do not auto-rotate the hero after a choice.

## Developer notes
- Use stable connection_type values: love, friendship, family, work.
- Display human-friendly display labels exactly as above. Keep the existing navigation (Home, Astrology, Zodiac, Cards, Match).
- Support both dark and light themes with existing brand tokens, accessible focus/keyboard selection, screen-reader labels, and 48px minimum touch targets.
- Preserve privacy and consent, and ensure the share preview defaults to no personally identifying birth data.
- Use the existing compatibility system as entertainment and a self-reflection conversation aid, not a scientific relationship assessment.
- This specification is a design handoff; no deployed app code has been edited.

## Additional hero
Use hero-two-men.jpg and home-two-men.jpg as a relationship-neutral alternative for appropriate Lover, Friend, Family or Coworker experiences. Do not determine the relationship type from the people depicted. The member must explicitly select the context.
