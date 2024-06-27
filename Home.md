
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

Call Change Language methods can directly use

Example of can be found @ Youtube: https://youtu.be/3rAR3AMReqE
