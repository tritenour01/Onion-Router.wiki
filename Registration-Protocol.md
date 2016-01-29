Register Protocol

1. Router sends init packet containing public key

        {
            command: "init",
            data: {identification pub key}
        }
	
2. Lookup sends identification challenge

        {
            command: "challenge",
            data: {challenge value}
        }
	
3. Router signs challenge and sends challenge-response

        {
            command: "challenge-response",
            data: {signed challenge value}
        }
	
4. Lookup's response varies based on if the signed value is correct:

    Failure: The response is challenge-failure and the connection is closed
	
        {
            command: "challenge-failure"
        }
		
    Success: The response is challenge-success and whether or not data is required
	
        {
            command: "challenge-success",
            data: "required"
        }
		
        or
		
        {
            command: "challenge-success",
            data: "optional"
        }
		
    data is required on initial registration or after being offline for a prolonged amount of time; otherwise, data is optional
		
5. Router sends data message, regardless of if data is required or optional this
   must be sent. If data is required all fields are sent. If data is optional
   a empty set or any updated data is sent

        {
            command: "data",
            data: {host, port, and onion pub key}
        }
	
6. Lookup commits the data to memory and sends done packet

        {
            command: "done"
        }
	
7. The Router closes the socket