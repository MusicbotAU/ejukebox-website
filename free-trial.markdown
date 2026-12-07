---
layout: default
title: Free 7-Day Music Trial for Your Venue
description: Free 7-day streaming trial. Pick a channel and get a private ad-free stream URL by SMS, no credit card. Ask about the 30-day in-venue trial.
schema_service: Free 7-day eJukebox music trial for Australian venues
service_type: Free trial of a commercial background music and jukebox service
howto:
  name: How to start your free 7-day eJukebox music trial
  description: Get a private, ad-free music stream running in your Australian venue in about two minutes, with no credit card and nothing to install.
  total_time: PT2M
  cost: 0
  supply:
    - An Australian mobile number
  tool:
    - Any web browser, phone, tablet, computer or Sonos speaker
  steps:
    - name: Choose your channel
      text: Pick the channel that suits your venue - Hits, Smooth, Rock or Country. Every channel is curated by Australian music directors, ad-free, and free of explicit lyrics.
      url: /free-trial.html
    - name: Fill in the trial form
      text: Enter your full name, email address and Australian mobile number, then agree to receive your trial link by SMS. No credit card is required.
      url: /free-trial.html
    - name: Get your private stream URL by SMS
      text: Your own private streaming URL is sent to your mobile within seconds of submitting the form.
    - name: Play it through your existing sound system
      text: Open the URL in any browser or streaming device and play it through the speakers you already have. You can stream on up to three devices at once for the seven days.
    - name: Ask about the 30-day in-venue trial
      text: On the Core and Complete plans, eJukebox can install the full system with hardware and setup covered and run it live in your venue free for 30 days.
      url: /contact/
schema_about: [streaming-media, background-music]
---

<div class="trial-page-hero">
  <div class="trial-hero-glow"></div>
  <div class="trial-hero-content">
    <span class="trial-hero-badge"><i class="fas fa-gift"></i> Risk-Free Offer</span>
    <h1>Free 7-Day Streaming Trial</h1>
    <p>Pick a channel, get your own private ad-free stream, and hear exactly how eJukebox sounds in your room. No credit card, nothing to install.</p>
    <p class="trial-hero-scope"><i class="fas fa-circle-info"></i> This trial is <strong>streaming only</strong>: unlimited listening on the channel you choose, with no song requests or interactive features. Want your customers requesting songs from their phones? That's the <a href="/contact/">free 30-day in-venue trial</a>.</p>
  </div>
</div>

<div class="trial-form-section">
  <div class="trial-form-container">
    <div class="trial-form-left">
      <h2><i class="fas fa-headphones-alt"></i> What You'll Get</h2>
      <div class="trial-benefits">
        <div class="trial-benefit">
          <div class="benefit-icon"><i class="fas fa-music"></i></div>
          <div class="benefit-content">
            <h4>Premium Music Channels</h4>
            <p>Choose from Hits, Smooth, Rock, or Country - professionally curated for business environments</p>
          </div>
        </div>
        <div class="trial-benefit">
          <div class="benefit-icon"><i class="fas fa-ban"></i></div>
          <div class="benefit-content">
            <h4>100% Ad-Free</h4>
            <p>No interruptions, no commercials - just continuous, high-quality music</p>
          </div>
        </div>
        <div class="trial-benefit">
          <div class="benefit-icon"><i class="fas fa-shield-alt"></i></div>
          <div class="benefit-content">
            <h4>Family Friendly</h4>
            <p>All explicit content filtered out - safe for all customers and venues</p>
          </div>
        </div>
        <div class="trial-benefit">
          <div class="benefit-icon"><i class="fas fa-link"></i></div>
          <div class="benefit-content">
            <h4>Your Private Stream URL</h4>
            <p>Get your own unique streaming URL sent directly to your phone via SMS</p>
          </div>
        </div>
        <div class="trial-benefit">
          <div class="benefit-icon"><i class="fas fa-display"></i></div>
          <div class="benefit-content">
            <h4>Up to 3 Connections</h4>
            <p>Stream on multiple devices simultaneously during your trial</p>
          </div>
        </div>
      </div>
      
      <div class="trial-trust-badges">
        <div class="trust-badge">
          <i class="fas fa-lock"></i>
          <span>Secure & Private</span>
        </div>
        <div class="trust-badge">
          <i class="fas fa-credit-card"></i>
          <span>No Credit Card</span>
        </div>
        <div class="trust-badge">
          <i class="fas fa-clock"></i>
          <span>Instant Access</span>
        </div>
      </div>
    </div>
    
    <div class="trial-form-right">
      <div class="trial-form-card">
        <div class="form-header">
          <h3><i class="fas fa-rocket"></i> Get Started Now</h3>
          <p>Fill out the form below and receive your streaming URL via SMS within seconds</p>
        </div>
        
        <form id="trialSignupForm" class="trial-form">
          <div class="form-group">
            <label for="fullName"><i class="fas fa-user"></i> Full Name</label>
            <input type="text" id="fullName" name="Full Name" required placeholder="Enter your full name">
          </div>
          
          <div class="form-group">
            <label for="email"><i class="fas fa-envelope"></i> Email Address</label>
            <input type="email" id="email" name="Email Address" required placeholder="your@email.com">
          </div>
          
          <div class="form-group">
            <label for="phone"><i class="fas fa-mobile-alt"></i> Phone Number (Australian Mobile)</label>
            <input type="tel" id="phone" name="Phone Number" required placeholder="04XX XXX XXX" pattern="^(\+?61\s?|0)4[0-9\s]{8,12}$">
            <span class="form-hint">We'll SMS your unique streaming URL to this number</span>
          </div>
          
          <div class="form-group">
            <label for="channel"><i class="fas fa-broadcast-tower"></i> Choose Your Channel</label>
            <div class="channel-selector">
              <input type="radio" id="channelHits" name="Channel" value="Hits" checked>
              <label for="channelHits" class="channel-option">
                <i class="fas fa-star"></i>
                <span class="channel-name">Hits</span>
                <span class="channel-desc">Pop & Chart Toppers</span>
              </label>
              
              <input type="radio" id="channelSmooth" name="Channel" value="Smooth">
              <label for="channelSmooth" class="channel-option">
                <i class="fas fa-glass-martini"></i>
                <span class="channel-name">Smooth</span>
                <span class="channel-desc">Easy Listening</span>
              </label>
              
              <input type="radio" id="channelRock" name="Channel" value="Rock">
              <label for="channelRock" class="channel-option">
                <i class="fas fa-guitar"></i>
                <span class="channel-name">Rock</span>
                <span class="channel-desc">Classic & Modern Rock</span>
              </label>
              
              <input type="radio" id="channelCountry" name="Channel" value="Country">
              <label for="channelCountry" class="channel-option">
                <i class="fas fa-hat-cowboy"></i>
                <span class="channel-name">Country</span>
                <span class="channel-desc">Country & Western</span>
              </label>
            </div>
          </div>
          
          <div class="form-group checkbox-group">
            <label class="checkbox-label">
              <input type="checkbox" id="consent" name="consent" required>
              <span class="checkmark"></span>
              <span class="checkbox-text">I agree to receive my trial URL via SMS and occasional updates about eJukebox services</span>
            </label>
          </div>
          
          <button type="submit" class="submit-btn" id="submitBtn">
            <span class="btn-text"><i class="fas fa-paper-plane"></i> Start My Free Trial</span>
            <span class="btn-loading"><i class="fas fa-spinner fa-spin"></i> Processing...</span>
          </button>
        </form>
        
        <div id="formSuccess" class="form-success" style="display: none;">
          <div class="success-icon"><i class="fas fa-check-circle"></i></div>
          <h3>You're All Set! 🎉</h3>
          <p class="success-message"></p>
          <div class="success-details">
            <div class="success-item">
              <i class="fas fa-link"></i>
              <span>Your Stream URL:</span>
              <a href="#" class="stream-url" target="_blank"></a>
            </div>
            <div class="success-item">
              <i class="fas fa-calendar"></i>
              <span>Valid Until:</span>
              <strong class="expiry-date"></strong>
            </div>
          </div>
          <p class="sms-note"><i class="fas fa-sms"></i> Check your phone - we've also sent these details via SMS!</p>
          <a href="#" class="listen-now-btn stream-url-btn" target="_blank">
            <i class="fas fa-play-circle"></i> Start Listening Now
          </a>
        </div>
        
        <div id="formError" class="form-error" style="display: none;">
          <div class="error-icon"><i class="fas fa-exclamation-triangle"></i></div>
          <h3>Oops! Something went wrong</h3>
          <p class="error-message"></p>
          <button type="button" class="retry-btn" onclick="resetForm()">
            <i class="fas fa-redo"></i> Try Again
          </button>
        </div>
      </div>
    </div>
  </div>
</div>

{% include photo-band.html src="/assets/images/stock/phone-laptop.jpg" alt="Setting up a free 7-day eJukebox streaming trial on a phone and laptop for an Australian venue" caption="Your private stream, on a device you already own." %}

<div class="trial-faq-section">
  <h2><i class="fas fa-question-circle"></i> Frequently Asked Questions</h2>
  <div class="faq-grid">
    <div class="faq-item">
      <h4><i class="fas fa-credit-card"></i> Do I need a credit card?</h4>
      <p>No! The 7-day trial is completely free with no payment information required.</p>
    </div>
    <div class="faq-item">
      <h4><i class="fas fa-clock"></i> How long does the trial last?</h4>
      <p>Your trial lasts for 7 days from the moment you sign up, and your URL expires automatically after that. If you want longer, and the full interactive system rather than just the stream, ask us about the <a href="/contact/">free 30-day in-venue trial</a> on Core and Complete.</p>
    </div>
    <div class="faq-item">
      <h4><i class="fas fa-random"></i> Can I switch channels?</h4>
      <p>During the trial you'll have access to one channel. Want to try another? Simply sign up again with a different channel!</p>
    </div>
    <div class="faq-item">
      <h4><i class="fas fa-user-plus"></i> What happens after the trial?</h4>
      <p>We'll reach out to see how you enjoyed eJukebox. If you'd like to continue, we'll set you up with a full subscription.</p>
    </div>
  </div>
</div>

<script>
// Azure Function URL for trial signup
const AZURE_FUNCTION_URL = 'https://whisperscape-sms-form-response.azurewebsites.net/api/UrlProvisionWebhook';

document.getElementById('trialSignupForm').addEventListener('submit', async function(e) {
  e.preventDefault();
  
  const submitBtn = document.getElementById('submitBtn');
  const form = document.getElementById('trialSignupForm');
  const successDiv = document.getElementById('formSuccess');
  const errorDiv = document.getElementById('formError');
  
  // Show loading state
  submitBtn.classList.add('loading');
  submitBtn.disabled = true;
  
  // Gather form data - strip all spaces from phone number
  const phoneRaw = document.getElementById('phone').value.trim();
  const phoneClean = phoneRaw.replace(/\s/g, ''); // Remove all spaces
  
  const formData = {
    'Full Name': document.getElementById('fullName').value.trim(),
    'Email Address': document.getElementById('email').value.trim(),
    'Phone Number': phoneClean,
    'Channel': document.querySelector('input[name="Channel"]:checked').value,
    'trialType': 'free'
  };
  
  try {
    const response = await fetch(AZURE_FUNCTION_URL, {
      method: 'POST',
      mode: 'cors',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      body: JSON.stringify(formData)
    });
    
    // Check if response is OK before parsing
    if (!response.ok) {
      const errorText = await response.text();
      console.error('Server error response:', errorText);
      throw new Error(`Server error: ${response.status} - ${errorText || 'Unknown error'}`);
    }
    
    const result = await response.json();
    
    if (response.ok && result.success) {
      // Success!
      form.style.display = 'none';
      successDiv.style.display = 'block';
      
      // Populate success details
      const streamUrl = result.streamUrl || `https://listen2.ejukebox.net/${result.urlSuffix}`;
      document.querySelector('.success-message').textContent = result.existingTrial 
        ? `Great news! You already have an active ${result.channel} trial.`
        : `Your ${result.channel} music stream is now ready!`;
      
      document.querySelectorAll('.stream-url').forEach(el => {
        el.href = streamUrl;
        el.textContent = streamUrl;
      });
      document.querySelectorAll('.stream-url-btn').forEach(el => {
        el.href = streamUrl;
      });
      document.querySelector('.expiry-date').textContent = result.expiryDateFormatted || new Date(result.expiryDate).toLocaleDateString('en-AU');

      if (window.ejxTrack) {
        ejxTrack(result.existingTrial ? 'trial_existing' : 'trial_signup', {
          form_name: 'free_trial', form_location: 'free_trial_page', channel: result.channel || formData['Channel']
        });
      }
      
    } else {
      // Error from server
      throw new Error(result.error || 'Failed to create trial. Please try again.');
    }
    
  } catch (error) {
    console.error('Form submission error:', error);
    if (window.ejxTrack) { ejxTrack('form_error', { form_name: 'free_trial', form_location: 'free_trial_page' }); }
    form.style.display = 'none';
    errorDiv.style.display = 'block';
    document.querySelector('.error-message').textContent = error.message || 'An unexpected error occurred. Please try again.';
  } finally {
    submitBtn.classList.remove('loading');
    submitBtn.disabled = false;
  }
});

function resetForm() {
  const form = document.getElementById('trialSignupForm');
  const successDiv = document.getElementById('formSuccess');
  const errorDiv = document.getElementById('formError');
  
  form.style.display = 'block';
  successDiv.style.display = 'none';
  errorDiv.style.display = 'none';
  form.reset();
}

// Phone number formatting
document.getElementById('phone').addEventListener('input', function(e) {
  let value = e.target.value.replace(/\D/g, '');
  
  // Handle various formats
  if (value.startsWith('61')) {
    value = '0' + value.substring(2);
  }
  
  // Format as 04XX XXX XXX
  if (value.length > 4 && value.length <= 7) {
    value = value.substring(0, 4) + ' ' + value.substring(4);
  } else if (value.length > 7) {
    value = value.substring(0, 4) + ' ' + value.substring(4, 7) + ' ' + value.substring(7, 10);
  }
  
  e.target.value = value;
});
</script>
