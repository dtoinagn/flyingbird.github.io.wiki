# Example 1: Unblocking team during database migration POC from Oracle to AWS
**Scenario**
You and your team were working on the database migration POC from Oracle to AWS Aurora. However, during the development, the team ran into a significant issue with schema conversion that was causing delays and blocking further progress in the development pipeline.

**Task**
Your task was to identify the root cause of the issue, find a solution, and ensure that the team could proceed with the migration and development activities without further delays.

**Action**
Diagnosis: You started by investigating the specific issue with the schema conversion. After digging into the problem, you identified that the schema conversion tool (AWS SCT) was struggling to handle certain complex Oracle-specific data types and queries, which was causing errors during conversion and blocking the migration pipeline.

Collaboration: Instead of waiting for the team to figure it out on their own, you organized a meeting with the key stakeholders: the database engineers, the developers, and AWS support. You initiated a collaborative effort to isolate the problematic queries and data structures.

Solution: After consulting with the AWS team and exploring potential solutions, you decided to create a custom script to handle the conversion of these complex data types and queries, bypassing the limitations of the automated tool. You also set up parallel workstreams, allowing the team to continue working on less complex parts of the migration while the issue was being resolved.

Communication: You ensured constant communication with the team, providing updates on the progress and expected resolution timeline, which helped reduce uncertainty and frustration.

**Result**
The issue was resolved within a few days, and the team was able to proceed with the migration. The custom script you developed was then integrated into the migration pipeline, ensuring that similar issues wouldn’t block progress in the future. By unblocking the team's progress, you kept the project on schedule and minimized downtime, allowing the migration POC to be completed successfully.

**Key Takeaways**:
Proactive leadership: You took initiative to solve a problem that was stalling the entire team.
Collaboration: You involved the necessary stakeholders to expedite the problem-solving process.
Impact: The team was unblocked, able to continue development, and the project stayed on track.
This example demonstrates your ability to unblock processes, troubleshoot effectively, and lead the team through obstacles.