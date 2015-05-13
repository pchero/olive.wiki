## Index
#### [Concept](#concept)
- [Principle](#principle)
- [Resource](#resource)

#### [Resources](#resources)
- [Campaign](#campaign)
- [Plan](#plan)
- [Agent](#agent)
- [Dial list](#dial-list)
- [Result](#result)

#### [Dial mode](#dial_mode)
- [Predictive](#predictive)
- [Power](#power)
- [Sms](#sms)
- [Desktop](#desktop)
- [Email](#email)
- [Fax](#fax)

## Concept
#### Principle
Olive has a 5W1H principle.
- Campaign : Determine why make a call.(Why makes a call)
- Agent : Determine who get a call after answer.(Who makes a call)
- Dial list : Determine where/what call heading for.(Where this call heading for using what)
- Plan : Determine how/when to make a call.(How to make a call and when we make a call)

#### Resource
- Olive manage 1 main resource - Campaign.
- Olive consider there are 3 sub resources.
- Olive checks 1 main resource and 3 sub resources. If available all of them, then it makes a call.

![Basic concept](http://pchero21.com/wp-content/uploads/2015/05/olive_concept.png)

## Resources
#### Campaign
- Set agent group, plan, dial list.
- Move to next campaign

#### Agent
When customer answered to call, then call will be transferred to agent.
- Agent status management(busy, logoff, ready, not-ready, after call work)

#### Plan
Dial strategy. Determine which dial info would be dialling.
- UUI delivery.(Determine which X-header will be used)
- Answer handle.(Determine what kind of voice answer handle. -human, machine, not sure)
- Dial mode(power, predictive, desktop, sms, ...)
- Determine which dial number would be used.
- Determine how many diallings. (Service level)
- Determine which trunk will be used.

#### Dial list
Customer list.
- Dial numbers.
- UUI info.

#### Result
Dial result info.
- Result(dial result, answer result-voice/machine/not sure, transfer result)
- When(timestamp for dialing/dial end)
- Whom(customer dial number info)
- how(Campaign, Plan info)
- who(transferred agent info-if transferred)

## Dial mode
#### Predictive
- Predict how many call will be answer or not answer.
- Calculate automatically then make a call.
- Working on it.

#### Power
- Make a call and play recorded message.
- Not working yet.

#### Sms
- Send a sms messages.
- Not working yet.

#### Desktop
- Get the answer from agent then make call to customer.
- Not working yet.

#### Email
- Send a email.
- Not working yet.

#### Fax
- Send a fax.
- Not working yet.