Once the CloudFormation stack has finished updating, navigate to `AWS DeepLens` on the console. Click the `Deeplens-Doorman` project. 

NOTE: Plug in and press the button on the DeepLens to turn it on. The Wi-Fi light should be on.
***

You should see something similar to the image below. Click `Edit`, highlighted by the red box.

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-01.png|alt=click edit project]]

You should see details about the project. Find and click the `Function` dropdown.

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-02.png|alt=click function dropdown]]

Find and click the `Version` dropdown.

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-03.png|alt=click version dropdown]]

Find the _latest_ version of the lambda function (it should be the biggest number in the dropdown).

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-04.png|alt=click latest version on the dropdown]]

Click `Deploy to Device` as shown above.

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-05.png|alt=click deploy device]]

Select the device (NY currently only has one registered) and click `Review`.

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-06.png|alt=click the device and review]]

Click `Deploy` to deploy the project to the device.

[[https://github.com/pariveda-serverless/ny-doorman/blob/master/instruction-images/ny-doorman-instructions-07.png|alt=click the device and review]]

The project should have successfully deployed to the device! Have fun! 🎉 

NOTE: The DeepLens is ready and working when all 3 blue lights are lit up!