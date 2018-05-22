# Usage of Gui Profiles in TorqueLab

For now it's mostly only a reference containing informations about the usage of the Profiles with GuiControls. 

## Wiki features

### BaseProfiles
in _baseProfiles.cs_
```
ToolsDefaultProfile
ToolsDefaultProfile_NM
ToolsEditorProfile
ToolsToolTipProfile
ToolsFillContainer
ToolsFillSection
ToolsFillContent

ToolsTransDarker_25
ToolsTransDarker_75

ToolsTransLighter_25
ToolsTransLighter_75
ToolsMenuBarProfile
ToolsZoneDrop
ToolsZonePreview
```
in _containers.prof.cs_
```
ToolsBoxContainer
ToolsBoxPanel
ToolsBoxPanel_S1

ToolsBoxSection
ToolsBoxRollout
ToolsBoxContent

ToolsWindowProfile
ToolsWindowPanel

ToolsRolloutBase
ToolsRolloutBase_S1

ToolsScrollProfile
ToolsTabBookMain
ToolsTabBookMain_S1
ToolsBitmapBorderProfile
```

in _Clickables.prof.cs_
```
ToolsButtonBase
ToolsButtonBase_S1
ToolsButtonBase_L
ToolsButtonBase_Toggle
ToolsButtonAlt

ToolsIconButton
ToolsIconButton_S1
ToolsIconPlugin
ToolsIconPalette

ToolsRadioBase
ToolsCheckBoxBase
```
in TextDisplay.prof.cs_
```
ToolsTextBase
ToolsTextBase_R
ToolsTextBase_C
ToolsTextBase_L1
ToolsTextBase_L1_R
ToolsTextBase_L1_C
ToolsTextBase_S1
ToolsTextBase_S1_R
ToolsTextBase_S1_C
ToolsTextBase_H

ToolsTextBase_ML
ToolsTextBase_List

ToolsTextLabel
ToolsTextLabel_R
ToolsTextLabel_C
ToolsTextLabel_S1
ToolsTextLabel_S1_R
ToolsTextLabel_S1_C
ToolsTextLabel_H

ToolsTextEdit
ToolsTextEdit_S1
ToolsTextEdit_Num
ToolsTextEdit_Slider

```
in _ValueDisplay.prof.cs_
```
ToolsSliderProfile
ToolsSliderMarker
ToolsProgressBar
```

in _Listing.prof.cs_
```
ToolsDropdownBase
ToolsDropdownBase_S1

ToolsTreeViewProfile
ToolsTreeViewProfile_S1

ToolsListBoxProfile
```


## Profile names reassignements

ToolsGroupBorderProfile = ToolsBitmapBorderProfile
ToolsGuiAutoSizeTextProfile = ToolsTextBase
ToolsGuiMLTextProfile = ToolsTextBase_ML
ToolsGuiOverlayProfile = ToolsOverlayProfile
ToolsGuiProgressTextProfile = ToolsTextBase_L1
ToolsGuiTextRightProfile = ToolsTextBase_R
ToolsProgressBitmapProfile = ToolsProgressBar