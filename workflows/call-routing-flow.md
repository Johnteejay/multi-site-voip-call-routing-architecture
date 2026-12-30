# Call routing flow

1. Call arrives on a site number through the SIP trunk.
2. Time conditions check local opening hours and the holiday schedule for that site.
3. During hours, the call enters the site queue with the site name announced to agents through caller ID presentation.
4. If the queue is full or the ring time expires, the call overflows to the nominated backup site or shared answering queue.
5. Outside hours, the call follows the after hours route: voicemail with transcription to the CRM, an answering service, or an on call mobile, based on the number dialled.
6. If the site is unregistered or the trunk is down, failover routing sends the number to the backup destination and alerts the administrator.
7. Every call is logged with site, queue, overflow reason, and outcome for reporting.
