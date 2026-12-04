---
layout: seller
title: Acquisition Interests
h1: Acquisition Interests.
permalink: /buyers/
description: Share acquisition criteria for privately held operating businesses and related commercial real estate.
lead: Family offices, private equity firms, independent sponsors, strategic acquirers and qualified individual buyers can share their acquisition criteria.
---

<p>We use the information to understand your interests and follow up where appropriate. Submitting an inquiry does not establish buy-side representation or a fiduciary relationship. Please leave sensitive information out of this initial inquiry.</p>

<form name="buyer-inquiry" method="POST" action="{{ '/buyers/thanks/' | relative_url }}" data-netlify="true" netlify-honeypot="bot-field" class="seller-form">
  <input type="hidden" name="form-name" value="buyer-inquiry">
  <div hidden><label for="buyer-bot-field">Leave this field empty</label><input id="buyer-bot-field" name="bot-field" tabindex="-1" autocomplete="off"></div>
  <fieldset>
    <legend>Contact Information</legend>
    <div class="seller-form-grid">
      <div><label for="buyer-name">Full name (required)</label><input id="buyer-name" name="full-name" autocomplete="name" required></div>
      <div><label for="buyer-email">Business email (required)</label><input id="buyer-email" name="email" type="email" autocomplete="email" required></div>
      <div><label for="buyer-company">Company or investment firm</label><input id="buyer-company" name="organization" autocomplete="organization"></div>
    </div>
  </fieldset>
  <fieldset>
    <legend>Acquisition Criteria</legend>
    <div class="seller-form-grid">
      <div><label for="buyer-industry">Industry</label><input id="buyer-industry" name="industry"></div>
      <div><label for="buyer-geography">Geography</label><input id="buyer-geography" name="geography"></div>
      <div><label for="buyer-ebitda">Target EBITDA</label><input id="buyer-ebitda" name="target-ebitda"></div>
      <div><label for="buyer-ev">Enterprise value range</label><input id="buyer-ev" name="enterprise-value"></div>
      <div><label for="buyer-structure">Acquisition structure</label><input id="buyer-structure" name="acquisition-structure"></div>
      <div><label for="buyer-timeline">Acquisition timeline</label><input id="buyer-timeline" name="timeline"></div>
    </div>
    <label for="buyer-property">Real estate requirements</label>
    <textarea id="buyer-property" name="real-estate-requirements" rows="3"></textarea>
  </fieldset>
  <p id="buyer-privacy">See <a href="{{ '/contact/' | relative_url }}#privacy">Inquiry Privacy</a> for how we use submissions.</p>
  <label class="seller-checkbox" for="buyer-contact-consent"><input id="buyer-contact-consent" type="checkbox" name="contact-consent" value="yes" aria-describedby="buyer-privacy" required><span>I authorize {{ site.professional_name | escape }} to contact me regarding this inquiry (required).</span></label>
  <button type="submit" class="seller-button">Submit Acquisition Interests</button>
</form>
