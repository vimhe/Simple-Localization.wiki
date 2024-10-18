
## Welcome to the Simple Localization with CSV wiki!
Simple Localization with CSV - Readme - 2024

## Test Example Map
Open Unreal Editor. 
![image](https://github.com/vimhe/Simple-Localization/assets/118166128/cf61fc05-1cf8-4ff5-8ad8-b0788f48f28c)

## Modify localization data
Add other data tables and put them in this folder
![image](https://github.com/vimhe/Simple-Localization/assets/118166128/451e69f1-8b49-4bf2-ba16-89d660e12761)

## Change Language
Blueprint method: 
![image](https://github.com/vimhe/Simple-Localization/assets/118166128/5a1be6bb-6329-4803-b7a7-633e7331678a)

C++ method:
	UGameInstance* GameInstance = UGameplayStatics::GetGameInstance(this);
	ULocalizationSubsystem* LocalizationSubsystem = GameInstance->GetSubsystem<ULocalizationSubsystem>();
	LocalizationSubsystem->SetLanguage("English");

## Get Localization Data
Blueprint method:
![image](https://github.com/vimhe/Simple-Localization/assets/118166128/9b73c5f7-cedd-4772-9875-ecea8027f8e1)

C++ method:
	UGameInstance* GameInstance = UGameplayStatics::GetGameInstance(this);
	ULocalizationSubsystem* LocalizationSubsystem = GameInstance->GetSubsystem<ULocalizationSubsystem>();
	FString text = LocalizationSubsystem->Localize("Menu.Title");

## How to Add Another Language
Add a column language on CSV
![image](https://github.com/vimhe/Simple-Localization/assets/118166128/c482918a-9be5-4c2f-968f-a5cbf5cbf2d9)

##  example: Japanese
Add Japanese text on csv

![image](https://github.com/user-attachments/assets/96a95ff2-4a65-4f51-a40e-438369d1dd17)
![image](https://github.com/user-attachments/assets/28b4aebd-c6db-44ce-9217-58cea4729a19)

close csv.
## open unreal,open blueprint MenuWidget
![image](https://github.com/user-attachments/assets/1704a2a7-4b7c-4b60-b742-413cc51a980c)

find LanCombo, find default options and add 日本語
![image](https://github.com/user-attachments/assets/736f9ba6-406d-4d1f-a831-9d83999c0fd3)

modify function LanguageChanged:
![image](https://github.com/user-attachments/assets/645e148b-9b5d-470b-a354-1e418fd9e619)

modify function GetNativeLanguage:
![image](https://github.com/user-attachments/assets/c9ccba19-a842-401e-ba5c-cb9b3e64be8d)

find c++ file: ULocalizationSubsystem.cpp,find SetLanguage function,add Japanese
`void ULocalizationSubsystem::SetLanguage(FString language)`

![image](https://github.com/user-attachments/assets/281a752e-edd9-4827-9470-97992945a71a)

This is the end. Let's see the running effect.Please close the csv file before running！

![image](https://github.com/user-attachments/assets/d4b7c437-18f9-43fa-9fb9-223a19656d09)

Call Change Language methods can directly use

Example of can be found @ Youtube: https://youtu.be/3rAR3AMReqE
