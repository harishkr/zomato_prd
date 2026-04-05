# PRD: Multi-Restaurant Single Order (MRSO)
## Zomato Platform Enhancement

**Document Version:** 1.0  
**Date:** April 5, 2026  
**Status:** In Development  
**Product Manager:** [PM Name]  
**Last Updated:** April 5, 2026

---

## 1. Executive Summary

This PRD outlines the Multi-Restaurant Single Order (MRSO) feature that enables Zomato users to browse, add items from multiple restaurants within a single order, and complete checkout in one transaction. This feature will increase average order value, improve customer convenience, and differentiate Zomato from competitors.

**Key Benefits:**
- Increased Average Order Value (AOV) by 25-40%
- Enhanced user convenience and platform stickiness
- Reduced friction in multi-stop ordering scenarios
- New revenue opportunities through cross-restaurant promotions

---

## 2. Problem Statement

### Current State
- Users can only order from one restaurant per order
- Customers wanting items from multiple restaurants must create separate orders
- This results in:
  - Multiple delivery fees
  - Multiple checkout processes
  - Lower order consolidation
  - Friction in user experience

### Customer Pain Points
1. **Delivery Inefficiency**: Users pay delivery fees for each restaurant separately
2. **Checkout Friction**: Multiple checkouts create abandonment
3. **Lost Opportunities**: Some users abandon carts rather than place multiple orders
4. **Time Consumption**: Multiple orders take longer to prepare and deliver

### Market Opportunity
- Competitors offer similar multi-restaurant capabilities (Uber Eats, DoorDash)
- Customer feedback shows 35% interest in multi-restaurant ordering
- Untapped potential in group/social ordering scenarios

---

## 3. Goals and Success Metrics

### Primary Goals
1. **Increase AOV**: Achieve 25-40% increase in average order value
2. **Improve Retention**: Increase repeat order frequency by 15%
3. **Reduce Abandonment**: Decrease cart abandonment by 12%
4. **Expand Market**: Capture group and social ordering use cases

### Success Metrics

| Metric | Target | Timeline |
|--------|--------|----------|
| Feature Adoption Rate | 30% of users try feature within 3 months | Month 3 |
| AOV Increase | +30% for users using MRSO | Month 2 |
| Cart Abandonment Reduction | -12% during MRSO usage | Month 2 |
| Order Frequency | +15% repeat orders with MRSO | Month 3 |
| Customer Satisfaction | 4.2/5.0 CSAT score | Month 1 |
| Merchant Participation | 80% of restaurants marked as MRSO-enabled | Month 1 |
| Delivery Efficiency | +20% consolidation rate | Month 2 |

---

## 4. Use Cases and User Scenarios

### Scenario 1: Group Office Lunch
**Users:** 4 office colleagues  
**Situation:** Friends want to order lunch from different restaurants within the same office campus  
**Current Flow:** 4 separate orders, 4 delivery fees  
**With MRSO:** 1 order, consolidated delivery  
**Benefit:** Saves delivery fees, single rider coordination

### Scenario 2: Date Night / Couple Dinner
**Users:** 2 people with different food preferences  
**Situation:** One wants pizza, the other wants sushi  
**Current Flow:** 2 separate orders or one person compromises  
**With MRSO:** 1 coordinated order from 2 restaurants  
**Benefit:** Relationship harmony, one delivery

### Scenario 3: Family Gathering
**Users:** 5-10 family members  
**Situation:** Hosting dinner for extended family with varied dietary preferences  
**Current Flow:** Multiple orders to different restaurants  
**With MRSO:** 1 master order from 3-4 restaurants  
**Benefit:** Simplified coordination, better pricing with volume

### Scenario 4: Corporate Event Management
**Users:** Event coordinator  
**Situation:** Ordering food for 50+ person corporate event  
**Current Flow:** Complex manual coordination with multiple vendors  
**With MRSO:** Single order from multiple restaurants with bulk pricing  
**Benefit:** Time savings, consolidated billing, easy modifications

### Scenario 5: Quick Bite + Dessert
**Users:** Individual customer  
**Situation:** User wants main course from one restaurant and dessert from another nearby spot  
**Current Flow:** 2 orders, 2 fees  
**With MRSO:** 1 order, consolidated delivery  
**Benefit:** Cost savings, convenience

---

## 5. User Stories

### User Story 1: Browse and Add from Multiple Restaurants
```
AS A customer
I WANT TO search for restaurants and add items from multiple 
  restaurants to my cart
SO THAT I can order food from my preferred restaurants in one transaction
```
**Acceptance Criteria:**
- User can see "Add from Another Restaurant" button
- Can search and browse restaurants while viewing existing cart
- Items from different restaurants are clearly grouped in cart
- Restaurants maintain separation in order display

### User Story 2: Manage Items by Restaurant
```
AS A customer
I WANT TO view, edit, and remove items grouped by restaurant
SO THAT I can easily manage my multi-restaurant order
```
**Acceptance Criteria:**
- Cart displays distinct sections for each restaurant
- Can adjust quantities per restaurant
- Can remove specific restaurants or individual items
- Subtotals shown per restaurant

### User Story 3: Intelligent Delivery Options
```
AS A customer
I WANT TO see consolidated delivery fee and time estimates
SO THAT I understand the cost and timing of a multi-restaurant order
```
**Acceptance Criteria:**
- Delivery fee calculated based on farthest restaurant
- Estimated time shows max delivery time across restaurants
- Option to see individual restaurant delivery details
- Clear breakdown of fees (delivery, restaurant charges, taxes)

### User Story 4: Merchant Opt-In
```
AS A restaurant owner
I WANT TO have control over whether my restaurant participates 
  in multi-restaurant orders
SO THAT I can manage kitchen operations and delivery logistics
```
**Acceptance Criteria:**
- Toggle to enable/disable MRSO participation in merchant dashboard
- Ability to set operational hour restrictions
- Dashboard shows MRSO order volume and metrics

### User Story 5: Grouping and Splitting Payments
```
AS A customer in a group scenario
I WANT TO group items by person and potentially split payments
SO THAT each person can track their own costs
```
**Acceptance Criteria:**
- Option to assign items to group members (optional)
- Display shows items grouped by person
- Option to split bill equally or by amount
- Payment flow allows multiple payment methods

### User Story 6: Discount and Promotion Orchestration
```
AS A customer
I WANT TO see applicable discounts across all restaurants
SO THAT I understand total savings and can optimize my order
```
**Acceptance Criteria:**
- Discounts clearly shown per restaurant and combined
- Promotion eligibility evaluated across all items
- Platform-wide discounts applied automatically
- Restaurant-specific discounts remain valid

---

## 6. Detailed Feature Description

### 6.1 Core Feature Components

#### A. Multi-Restaurant Cart
**Description:** Enhanced cart system that manages items from multiple restaurants

**Key Functionality:**
- Add items from 2-5 restaurants per order (configurable limit)
- Clear visual separation by restaurant
- Individual restaurant metrics (subtotal, delivery fee, estimated prep time)
- Persistent cart across sessions
- Real-time price and availability updates

**Constraints:**
- Maximum 5 restaurants per order (expandable based on learnings)
- Restaurants must be within defined geographical radius
- Both restaurants must be actively taking orders
- Automatic removal of unavailable restaurants

#### B. Intelligent Delivery Orchestration
**Description:** System that manages consolidated delivery logistics

**Delivery Models:**
1. **Consolidated Delivery:** Single rider visits all restaurants sequentially
   - Cost: 1x base delivery fee
   - Time: Sum of all prep times + inter-restaurant travel
   - Best for: Restaurants in close proximity

2. **Parallel Preparation + Consolidated Pickup:**
   - All restaurants prepare simultaneously
   - Rider picks up at scheduled time
   - Cost: 1x base delivery fee + coordination fee (configurable)
   - Time: Max prep time + travel

3. **Sequential Delivery (Selected Restaurants):**
   - When restaurants are far apart
   - Multiple micro-deliveries from consolidated order
   - Cost: Adjusted based on distance
   - Fallback option for edge cases

**Algorithm Logic:**
```
function calculateDeliveryOption(restaurants, userLocation) {
  1. Calculate distance between all restaurant pairs
  2. If distance <= threshold && all restaurants accept MRSO:
     → Offer consolidated delivery
  3. If distance > threshold:
     → Offer sequential delivery option
  4. Calculate fees based on delivery model
  5. Return optimal model + alternatives
}
```

#### C. Enhanced Checkout Experience
**Description:** New checkout flow optimized for multi-restaurant orders

**Features:**
- Single payment for all restaurants
- Subscription discount eligibility across all items
- Promo code application with multi-restaurant validation
- Bill breakdown by restaurant + consolidated totals
- Group payment/splitting UI (optional)
- Clear communication of delivery consolidation

**Checkout Stages:**
1. **Order Review:** Summary of all restaurants and items
2. **Address Confirmation:** Single address for all restaurants
3. **Delivery Options:** Choose consolidation preference
4. **Discounts & Promo:** Apply coupons with consolidated eligibility check
5. **Payment:** Single transaction
6. **Confirmation:** Multi-restaurant order details

#### D. Post-Order Experience
**Description:** Features supporting order tracking and modifications

**Features:**
- Unified order tracking across all restaurants
- Real-time status updates per restaurant
- Estimated delivery time (updated as restaurants finish)
- Individual chat with each restaurant
- Support for modifications up to restaurant cutoff time
- Consolidated order receipt with itemized breakdown

#### E. Merchant Dashboard Integration
**Description:** Tools for restaurants to manage MRSO orders

**Features:**
- Toggle to enable/disable multi-restaurant orders
- Separate metrics for MRSO vs regular orders
- MRSO order volume and AOV tracking
- Settings for operational constraints
- Integration with existing kitchen display system (KDS)
- Batch/group order handling in preparation display

---

### 6.2 Phase-Specific Features

#### Phase 1 (MVP): Core Multi-Restaurant Ordering
- Basic 2-restaurant multi-ordering
- Consolidated delivery for nearby restaurants
- Simple checkout flow
- Standard payment splitting

#### Phase 2: Advanced Features
- Up to 5 restaurants per order
- Automatic group detection (same address/location)
- Subscription discount stacking across restaurants
- Advanced bill splitting and group management

#### Phase 3: Intelligence & Recommendations
- AI-powered restaurant pairing recommendations
- Personalized combos across restaurants
- Predictive grouping for frequent users
- Loyalty program integration

### 6.3 Out of Scope (Phase 1)

- Cross-restaurant menu items (hybrid dishes)
- Restaurant collaboration/partnerships
- Scheduled group ordering
- B2B bulk ordering platform
- Live social ordering (friends can join mid-order)
- Item substitution across restaurants

---

## 7. Technical Requirements

### 7.1 Architecture Changes

#### New Services Required
1. **Multi-Restaurant Order Service**
   - Handle order creation across multiple restaurant entities
   - Manage restaurant sequences and dependencies
   - Orchestrate checkout and confirmation

2. **Consolidated Delivery Service**
   - Calculate optimal delivery routes
   - Manage rider assignment and routing
   - Coordinate between restaurants and delivery partners

3. **Multi-Restaurant Cart Service**
   - Persist cart with multiple restaurants
   - Real-time inventory and pricing sync
   - Group cart management

4. **Order Orchestration Service**
   - Coordinate order placement across restaurants
   - Handle rollback scenarios (partial order failure)
   - Manage fulfillment tracking

### 7.2 Data Model Changes

#### Enhanced Order Schema
```json
{
  "orderId": "string",
  "userId": "string",
  "orderType": "SINGLE_RESTAURANT | MULTI_RESTAURANT",
  "restaurants": [
    {
      "restaurantId": "string",
      "items": [
        {
          "itemId": "string",
          "quantity": "number",
          "customizations": "object",
          "price": "number"
        }
      ],
      "subtotal": "number",
      "restaurantDeliveryFee": "number",
      "estimatedPrepTime": "number"
    }
  ],
  "consolidatedDelivery": {
    "model": "CONSOLIDATED | SEQUENTIAL",
    "fee": "number",
    "estimatedDeliveryTime": "number",
    "riderId": "string (optional)"
  },
  "multiRestaurantMetadata": {
    "groupId": "string (optional)",
    "groupSize": "number",
    "paymentSplitConfig": "object"
  },
  "totalAmount": "number",
  "status": "PENDING | CONFIRMED | PREPARING | READY | OUT_FOR_DELIVERY | DELIVERED",
  "orderTimestamp": "datetime"
}
```

#### Cart Schema
```json
{
  "cartId": "string",
  "userId": "string",
  "restaurants": [
    {
      "restaurantId": "string",
      "items": [
        {
          "itemId": "string",
          "quantity": "number",
          "price": "number",
          "addedTimestamp": "datetime"
        }
      ]
    }
  ],
  "lastUpdated": "datetime",
  "expiryTime": "datetime"
}
```

### 7.3 API Endpoints

#### New Endpoints

```
POST /v1/carts/add-restaurant
  Add items from a new restaurant to existing cart
  Request: cartId, restaurantId, items[]
  Response: updatedCart

GET /v1/orders/multi-restaurant/{orderId}
  Fetches multi-restaurant order with status
  Response: orderDetails with per-restaurant status

POST /v1/orders/estimate-multi-restaurant
  Calculates delivery options and cost
  Request: restaurantIds[], userLocation
  Response: deliveryOptions[], totalEstimate

POST /v1/checkout/multi-restaurant
  Initiates checkout for multi-restaurant order
  Request: cartId, paymentMethod, deliveryPreference
  Response: checkoutSession, orderId

GET /v1/restaurants/{restaurantId}/mrso-settings
  Fetches MRSO configuration for a restaurant
  Response: isMRSOEnabled, operationalHours, constraints

PUT /v1/merchants/restaurants/{restaurantId}/mrso-settings
  Updates MRSO settings
  Request: settings, merchantAuth
  Response: updatedSettings
```

#### Modified Endpoints

```
POST /v1/orders/checkout
  Enhanced to handle multi-restaurant orders
  
GET /v1/orders/{orderId}
  Enhanced response for multi-restaurant orders
  
GET /v1/restaurants/search
  Added parameter: includeMultiRestaurant (boolean)
```

### 7.4 Integration Points

**External Services:**
- Payment Gateway: Support for single transaction across multiple merchants
- Delivery Management System: Route optimization for multi-stop deliveries
- Restaurant KDS Systems: Order routing to kitchen displays
- Loyalty/Subscription Service: Cross-restaurant discount eligibility
- Analytics and Reporting: Track MRSO metrics separately

### 7.5 Performance & Scalability

- Cart operations: Target < 200ms latency
- Checkout: < 2 second completion
- Order creation: Parallel restaurant confirmation (timeout: 30s)
- Real-time updates: WebSocket connections for multi-restaurant status
- Database: Denormalization for quick multi-restaurant queries

---

## 8. UI/UX Considerations

### 8.1 Key UX Flows

#### 1. Discovering the Feature
- Contextual prompts after single-restaurant browse
- "Add from Another Restaurant" CTA in cart
- Onboarding tooltip on first visit
- Dedicated MRSO landing/hub (v2)

#### 8.2 Visual Design Principles

**Restaurant Separation:**
- Clear visual cards for each restaurant
- Restaurant logo/branding maintained
- Distinct sections in cart with dividers
- Color-coded restaurant subtotals

**Delivery Communication:**
- Simple language for consolidation explanation
- Visual timeline showing prep + delivery
- Cost breakdown with clear fee labeling
- Savings communication when applicable

**Group Features:**
- Simple member assignment UI
- Clear split summary before payment
- QR code or link for group sharing (v2)

### 8.3 Mobile vs Desktop Considerations

**Mobile (Primary):**
- Swipeable restaurant cards in cart
- Sticky header showing total and restaurant count
- Bottom sheet for add restaurant
- Simplified bill splitting UI

**Desktop (Secondary):**
- Side-by-side restaurant columns
- Expanded breakdown tables
- Advanced group management UI

### 8.4 Accessibility
- Clear labeling of restaurant sections (aria-labels)
- Keyboard navigation between restaurant items
- High contrast for cost differentials
- Screen reader support for multi-section cart

---

## 9. Rollout & Launch Strategy

### 9.1 Phased Rollout

**Phase 0: Internal Testing (Week 1-2)**
- QA in staging environment
- Internal dogfooding
- Performance testing under load

**Phase 1: Beta (Week 3-4)**
```
Target: 5% of users
Criteria: Active users in metro cities
Focus: iOS app first, then Android
Metrics: Crash rate, adoption, AOV impact
```

**Phase 2: Wider Beta (Week 5-6)**
```
Target: 25% of users
Criteria: Expand to tier-2 cities where MRSO makes sense
Focus: Collector feedback on edge cases
Metrics: Refine delivery models, address bugs
```

**Phase 3: General Availability (Week 7+)**
```
Target: 100% of applicable users
Criteria: All metro and tier-2 cities
Focus: Marketing push and user education
Metrics: Adoption targets, AOV increase
```

### 9.2 Restaurant Enablement

1. **Soft Launch Communication:** Email partners about MRSO
2. **Dashboard Setup:** Provide MRSO toggle and settings in merchant portal
3. **Training Materials:** Video guides (5-10 min) on KDS integration
4. **Support Resources:** FAQ, helpline for merchant support
5. **Performance Dashboard:** Show MRSO-specific metrics and insights

### 9.3 Marketing Plan

- In-app banners: "Order from multiple restaurants in one go"
- Email campaign: Targeted to multi-order users
- Social media: Lifestyle content showing MRSO use cases
- Partnerships: Cross-promote with popular restaurant combinations
- Influencer: Partner with food/convenience influencers

---

## 10. Risk Analysis & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|-----------|
| **Delivery Complexity** | Orders take longer, customer dissatisfaction | High | Start with restaurants in tight geographic clusters, pre-plan routes |
| **Partial Order Failures** | Some restaurants confirm, others don't | Medium | Implement rollback logic, clear communication to users, refund handling |
| **Merchant Adoption** | Feature doesn't work if merchants don't enable | Medium | Gradual rollout, clear messaging on benefits (AOV increase typically +20% for merchants) |
| **Payment Gateway Issues** | Single transaction fails for multiple merchants | Low | Retry logic, fallback to sequential payments, comprehensive error handling |
| **Support Complexity** | Support volume increases due to multi-restaurant orders | Medium | Chatbot for common issues, detailed FAQ, proactive status updates |
| **Discrepancies in Real-time Pricing** | Items go out of stock after cart added | Medium | Refresh availability on checkout initiation, clear messaging on removals |
| **Delivery Partner Resistance** | Drivers hesitant about multi-stop orders | Medium | Incentivize with improved per-stop rates, test with willing partners first |
| **Cannibalization of Margin** | Cost of consolidation eats into profit | Low | Charge small consolidation fee if needed, optimize delivery logistics |

---

## 11. Success Criteria & Monitoring

### 11.1 Launch Readiness Checklist

- [ ] API endpoints tested and performing within SLA
- [ ] Cart service handles 10k concurrent users
- [ ] Delivery orchestration tested with 5+ restaurant combinations
- [ ] Payment processing tested across multiple restaurant merchants
- [ ] Merchant dashboard accessible and functional
- [ ] Customer support trained on MRSO flows
- [ ] Analytics tracking implemented
- [ ] Rollback plan documented and tested
- [ ] Performance under load validated (1000 simultaneous orders)
- [ ] Security: PII/payment data properly encrypted

### 11.2 Key Metrics Dashboard

**Daily Tracking:**
- Feature adoption rate (% new MRSO orders)
- Average order value for MRSO vs non-MRSO
- Cart abandonment rate (MRSO-specific)
- Error rate and rollback frequency

**Weekly Tracking:**
- Customer satisfaction scores (CSAT)
- Repeat order rate for MRSO users
- Delivery time compliance
- Support ticket volume

**Monthly Tracking:**
- Merchant participation rate
- Customer retention impact
- Revenue impact analysis
- Feature correlation with platform metrics

### 11.3 Decision Gates

**Week 2 (Stability):**
- Decision: Scale or hotfix?
- Criteria: <0.5% crash rate, <5% error rate

**Week 4 (Viability):**
- Decision: Expand to more cities?
- Criteria: >3% adoption, AOV +25%, CSAT >4.0

**Week 6 (Scale):**
- Decision: General availability?
- Criteria: >10% adoption in beta, positive merchant feedback

---

## 12. Technical Dependencies & Prerequisites

### 12.1 Platform Readiness

**Required:**
- ✅ Real-time inventory system
- ✅ Multi-merchant payment gateway
- ✅ Geolocation and routing service
- ✅ Order management system

**Should Have:**
- 🔧 Advanced analytics platform
- 🔧 A/B testing infrastructure
- 🔧 Fraud detection system

### 12.2 Partner Dependencies

- Delivery partners: Support for multi-stop orders in their systems
- Payment gateways: Handle split payments across merchants
- Restaurants: Dashboard updates for MRSO settings

---

## 13. Timeline & Roadmap

### Phase 1: MVP (6 weeks)
```
Week 1-2: Development & QA
Week 3-4: Internal testing, Beta (5%)
Week 5-6: Wider Beta (25%) + Fixes
```

### Phase 2: Enhancement (8 weeks)
```
Week 1-2: Expand to 5 restaurants per order
Week 3-4: Group payment splitting
Week 5-6: Subscription discount stacking
Week 7-8: Analytics & optimization
```

### Phase 3: Intelligence (12 weeks)
```
Week 1-4: AI-powered restaurant pairing
Week 5-8: Personalized MRSO recommendations
Week 9-12: Dynamic pricing & incentives for MRSO
```

---

## 14. Success Stories & Competitive Differentiation

### Why Zomato?

1. **Existing Strengths:**
   - Largest restaurant network in India/regions
   - Superior delivery infrastructure
   - Brand trust and user loyalty

2. **Competitive Advantages:**
   - Delivery fleet can handle complex routes better
   - Better restaurant relationships for coordination
   - Opportunity to differentiate from Swiggy and Uber Eats

3. **Expected Outcomes:**
   - 25-40% increase in AOV for MRSO users
   - Improved customer lifetime value through habit formation
   - Increased restaurant order frequency

---

## 15. Appendix

### A. Glossary
- **MRSO:** Multi-Restaurant Single Order
- **AOV:** Average Order Value
- **KDS:** Kitchen Display System
- **Consolidation:** Single delivery covering multiple restaurants
- **CSAT:** Customer Satisfaction Score

### B. Sample User Journeys

#### Journey 1: Office Colleague Group Lunch
```
1. User A opens Zomato, selects Pizza restaurant A → adds 2 pizzas
2. Sees "Add from Another Restaurant" prompt
3. Clicks → searches for Biryani spot → adds 2 orders
4. Sees unified cart with both restaurants
5. Delivery estimate shows: Consolidated delivery, 35 mins, ₹200 total fee
6. Checks out with credit card
7. Both restaurants notified of multi-restaurant group order
8. Receives real-time updates as each restaurant prepares
9. Single rider picks up from both locations → delivers together
```

#### Journey 2: Couple's Date Night
```
1. User viewing Italian restaurant with partner
2. Partner wants sushi instead
3. User clicks "Add from Instead of This" → searches sushi spots
4. Sees delivery consolidation option automatically shown
5. Confirms both restaurants
6. Both added to cart with split option visible
7. Proceeds to checkout → notes delivery consolidation
8. Sees savings of ₹100 compared to 2 separate orders
```

### C. Competitor Analysis

| Feature | Uber Eats | DoorDash | Zomato (Current) | Zomato (Proposed) |
|---------|-----------|----------|------------------|-------------------|
| Multi-Restaurant Orders | ✅ | ✅ | ❌ | ✅ |
| Consolidated Delivery | ✅ | ✅ | ❌ | ✅ |
| Group Ordering | ✅ | ✅ | ❌ | ✅ |
| Bill Splitting | Partial | ✅ | ❌ | ✅ |
| Subscription Integration | ✅ | Limited | ✅ | ✅ |

---

## 16. Open Questions & Notes for Refinement

1. **Geographic Constraints:** What is the maximum distance for consolidation? (Needs logistics input)
2. **Pricing:** Should we charge a consolidation fee? Or absorb as customer acquisition cost?
3. **Merchant Incentives:** What commission adjustment (if any) for MRSO orders?
4. **Payment Model:** Can we handle multiple merchant payments in single transaction securely?
5. **Scaling:** At what order volume does consolidation become logistics bottleneck?

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Apr 5, 2026 | [PM Name] | Initial PRD |
| 1.1 | TBD | TBD | Post-review updates |

---

**For Questions or Feedback:** [Contact PM]
