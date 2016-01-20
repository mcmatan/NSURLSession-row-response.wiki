Welcome to the NSURLSession-row-response wiki!


                      NSString* ErrorResponse = [[NSString alloc] initWithData:(NSData *)error.userInfo[AFNetworkingOperationFailingURLResponseDataErrorKey] encoding:NSUTF8StringEncoding];
                      NSLog(@"%@",ErrorResponse);
