# AWS Cloud Cost Cleanup Review

**Date:** December 2026  
**Environment:** AWS lab, US West (Oregon)

## Project Overview

After earning my AWS Certified Cloud Practitioner certification, I wanted to demonstrate my ability to analyze cloud costs. I completed a hands-on AWS lab and reviewed Amazon EBS resources to identify potential savings from storage right-sizing, performance optimization and cleanup of unnecessary resources.

## Objective

Identify storage capacity and performance settings that may exceed application needs, evaluate temporary recovery resources and review snapshot retention. Estimate potential cost savings while considering application performance, future storage needs and recovery requirements.

## Tools and Technologies

- AWS Management Console and Amazon EC2
- Amazon Elastic Block Store (EBS), gp3 volumes and snapshots
- Linux (`lsblk`, `df -h`, `resize2fs` and `cat`)

## Cost Review and Findings

### 1. AppLogs: Performance optimization

The performance review focused on comparing the provisioned IOPS and throughput settings for the AppLogs volume with the gp3 baseline.

| Setting | AppLogs | gp3 baseline performance |
| --- | ---: | ---: |
| Storage capacity | 20 GiB | N/A |
| IOPS | 6,000 | 3,000 |
| Throughput | 250 MiB/s | 125 MiB/s |

AppLogs was configured with double the baseline IOPS and throughput for a gp3 volume. Since provisioned performance above the baseline adds to storage costs, I identified this volume as a candidate for performance right-sizing.

![AppLogs volume configuration](display%20of%20modified%20changes%20to%20AppLogs%281%29.png)

*AppLogs performance settings displayed in the EBS console.*

**Estimated potential savings:** $20.00 per month.

**Recommendation:** Review application performance requirements before reducing IOPS and throughput.

### 2. New_App_Main: Storage right-sizing

The storage utilization review focused on the New_App_Main volume, which was configured with 50 GiB of storage, 3,000 IOPS and 250 MiB/s of throughput. Using the Linux `df -h` command, I confirmed 1% filesystem utilization at `/mnt/data-store` during the lab.

![Application volume capacity and performance settings](modify%20volume.png)

*New_App_Main volume configuration.*

![Linux storage utilization](linux%20instance_task%202.png)

*Linux terminal showing 1% filesystem utilization during the 30G stage of the lab.*

The low point-in-time utilization and above-baseline throughput make application storage a candidate for a right-sizing review.

**Estimated potential savings:** $7.40 per month from storage and throughput right-sizing.

**Recommendation:** Evaluate actual consumption, expected data growth and throughput needs. If a smaller EBS volume is appropriate, plan a migration to it rather than attempting an in-place capacity reduction.

### 3. Temporary recovery storage: Resource cleanup

During recovery testing, I used `lsblk` and `df -h` to inspect two mounted data volumes. The second block device had a capacity of 55 GiB. I expanded its filesystem and confirmed that the test file was readable and contained the expected text.

![Recovery volume utilization and file validation](restore%20ebs%20volume%20from%20existing%20snapshot.png)

*Linux output showing the 55 GiB recovery device, filesystem expansion and successful test file validation. The 50G application filesystem also shows 1% utilization.*

Removing temporary recovery storage once testing is complete and recovery requirements have been met can help reduce recurring storage costs.

**Estimated potential savings:** $4.40 per month if the temporary recovery volume is removed.

**Recommendation:** Confirm recovery and application requirements before removing temporary storage.

### 4. Snapshot retention: Completed cleanup action

I successfully deleted an EBS snapshot while retaining the completed application recovery snapshot, `App_Main_Snap`.

![Snapshot deletion and retained application snapshot](snapshot%20screenshot%281%29.png)

*AWS console confirmation of snapshot deletion and the retained application snapshot.*

**Recommendation:** Review snapshot retention regularly to avoid retaining backups beyond recovery requirements.

## Estimated Cost Impact

| Cost-saving opportunity | Estimated monthly savings |
| --- | ---: |
| AppLogs performance right-sizing | $20.00 |
| New_App_Main storage and throughput right-sizing | $7.40 |
| Temporary recovery volume removal | $4.40 |
| **Total potential monthly savings** | **$31.80** |
| **Annualized potential savings** | **$381.60** |

These figures represent estimated cost savings based on AWS pricing and lab resource configurations, not actual billing reductions. The annual estimate assumes consistent monthly savings over 12 months. Snapshot deletion is not included in the savings estimates.

## Cost Management Recommendations

- Match storage capacity to usage and expected growth.
- Match provisioned IOPS and throughput to application requirements.
- Remove temporary recovery resources once they are no longer needed.
- Establish snapshot retention policies and budget alerts, and review resource usage regularly.

## Project Outcome

The project identified three potential cost-saving opportunities with estimated monthly savings of $31.80 and potential annual savings of $381.60. The review also included the successful deletion of an EBS snapshot while retaining the application recovery snapshot.

The findings demonstrate how storage utilization, provisioned performance and resource retention can inform cost management decisions while accounting for application performance and recovery requirements.

## Project Documents

- [Project plan](cloud-cost-cleanup-review-project-plan%282%29.md)
- [Cost cleanup review results](Cloud%20Cost%20Cleanup%20Review%20Result.txt)

<!-- After publication, add the Medium project walkthrough link here. -->
