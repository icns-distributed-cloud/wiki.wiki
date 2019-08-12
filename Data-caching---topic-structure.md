# Topic structure for Caching-as-a-Service
## Topic rule
This rule was designed considering newspaper publishing and subscribing concept for better understanding.
1. A newspaper publisher publishes a newspaper. 
2. A subscriber subscribes the newspaper. 
3. The newspaper publisher sends the newspaper to a distributor(MQTT Broker).
4. The distributor prints and distributes the newspaper to the subscriber.

We focus on "What" because MQTT is "topic"-based communication.
Topic rule: big area/concept to small area/feature/data

For example
- myhome/groundfloor/livingroom/temperature
- USA/California/San Francisco/Silicon Valley
- 5ff4a2ce-e485-40f4-826c-b1a5d81be9b6/status
- Germany/Bavaria/car/2382340923453/latitude

## Concept of Caching-as-a-Service and its topics
![Messaging](https://drive.google.com/file/d/1LZrFspUezDBEWfY38GrjaG4ota8sMRwb/view?usp=sharing)

## Topics for **EDCrammer**
NOTE - EDCrammer: Efficient Data Crammer
### Subscribe
*  core/edge/+/feedback
*  core/edge/+/done_to_test

NOTE - '+' includes *sdc_1, sdc_2, sdc_3, and etc.*

### Publish
*  core/edge/*[sdc_1, sdc_2, sdc_3, and etc.]*/data
*  core/edge/*[sdc_1, sdc_2, sdc_3, and etc.]*/flow_control



## Topics for **SDC Managers**
NOTE - SDC Managers: Software-Defined Cache Managers
### Subscribe
*  core/edge/*[sdc_1, sdc_2, sdc_3, and etc.]*/data
*  core/edge/*[sdc_1, sdc_2, sdc_3, and etc.]*/flow_control

### Publish
*  core/edge/*[sdc_1, sdc_2, sdc_3, and etc.]*/feedback
*  core/edge/*[sdc_1, sdc_2, sdc_3, and etc.]*/done_to_test