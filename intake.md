---
layout: seller
title: Confidential Consultation
h1: Let's Discuss Your Business and What's Next.
permalink: /contact/
description: Share your business profile and ownership objectives with David Molina through the seller inquiry form.
lead: Whether you are ready to sell or beginning to evaluate your options, share a few details about your business and ownership objectives.
---

<p class="seller-form-notice">Please do not submit confidential financial statements, tax returns, customer lists, government contract documents or other sensitive records through this initial inquiry form.</p>
<p>Only fields marked required are needed to send an inquiry.</p>

<form name="meslo-intake" method="POST" action="{{ '/contact/thanks/' | relative_url }}" data-netlify="true" netlify-honeypot="bot-field" class="seller-form">
  <input type="hidden" name="form-name" value="meslo-intake">
  <div hidden><label for="seller-bot-field">Leave this field empty</label><input id="seller-bot-field" name="bot-field" tabindex="-1" autocomplete="off"></div>

  <fieldset>
    <legend>Contact Information</legend>
    <div class="seller-form-grid">
      <div><label for="full-name">Full name (required)</label><input id="full-name" name="Full Name" autocomplete="name" required></div>
      <div><label for="email">Business email (required)</label><input id="email" name="Email" type="email" autocomplete="email" required></div>
      <div><label for="phone-number">Phone number</label><input id="phone-number" name="Phone Number" type="tel" autocomplete="tel"></div>
      <div><label for="company-name">Company name (required)</label><input id="company-name" name="Company Name" autocomplete="organization" required></div>
      <div><label for="company-website">Company website</label><input id="company-website" name="company-website" type="url" autocomplete="url" placeholder="https://example.com"></div>
      <div><label for="city-state">City and state</label><input id="city-state" name="city-state"></div>
    </div>
  </fieldset>

  <fieldset>
    <legend>Business Profile</legend>
    {% include intake-selects.html fields=site.data.seller_intake.profile %}
  </fieldset>

  <fieldset>
    <legend>Ownership Objectives</legend>
    {% include intake-selects.html fields=site.data.seller_intake.objectives %}
  </fieldset>

  <fieldset>
    <legend>Business and Real Estate</legend>
    {% include intake-selects.html fields=site.data.seller_intake.property %}
  </fieldset>

  <fieldset>
    <legend>Additional Information</legend>
    <label for="ownership-context">What would you like us to understand about your business or ownership objectives?</label>
    <textarea id="ownership-context" name="ownership-context" rows="5"></textarea>
  </fieldset>

  <fieldset>
    <legend>Consent</legend>
    <div id="privacy">
      <p>We use inquiry details to review and respond to your request. Submissions are processed through Netlify Forms. Submitting an inquiry does not enroll you in marketing communications or establish a brokerage relationship.</p>
    </div>
    <label class="seller-checkbox" for="seller-contact-consent"><input id="seller-contact-consent" type="checkbox" name="contact-consent" value="yes" aria-describedby="privacy" required><span>I authorize {{ site.professional_name | escape }} to contact me regarding this inquiry (required).</span></label>
  </fieldset>

  <button type="submit" class="seller-button">Request a Confidential Consultation</button>
</form>

<div class="seller-section">
  <h2>Prefer to Schedule?</h2>
  <p><a href="{{ site.cta.scheduling }}">View David Molina's Calendly scheduling options</a>.</p>
</div>
