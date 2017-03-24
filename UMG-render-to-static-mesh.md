https://answers.unrealengine.com/questions/353532/rendering-a-umg-widget-on-a-static-mesh.html

return 으로 나온 terxture를 material parameter로 set 해주면 된다.

```
 /**
 * Renders a UMG Widget to a texture with the specified size.
 *
 * @param Widget        The widget to be rendered.
 * @param DrawSize    The size to render the Widget to. Also will be the texture size.
 * @return            The texture containing the rendered widget.
 */
 UTexture2D* UTextureUtilsBPLibrary::TextureFromWidget(UUserWidget *const Widget, const FVector2D &DrawSize)
 {
     if (FSlateApplication::IsInitialized()
         && Widget != NULL && Widget->IsValidLowLevel()
         && DrawSize.X >= 1 && DrawSize.Y >= 1)
     {
         TSharedPtr<SWidget> SlateWidget(Widget->TakeWidget());
         if (!SlateWidget.IsValid()) return NULL;
         TSharedPtr<FWidgetRenderer> WidgetRenderer = MakeShareable(new FWidgetRenderer(true));
         if (!WidgetRenderer.IsValid()) return NULL;
 
         UTextureRenderTarget2D *TextureRenderTarget = WidgetRenderer->DrawWidget(SlateWidget.ToSharedRef(), DrawSize);
         // Creates Texture2D to store RenderTexture content
         UTexture2D *Texture = UTexture2D::CreateTransient(DrawSize.X, DrawSize.Y, PF_B8G8R8A8);
 #if WITH_EDITORONLY_DATA
         Texture->MipGenSettings = TMGS_NoMipmaps;
 #endif
 
         // Lock and copies the data between the textures
         TArray<FColor> SurfData;
         FRenderTarget *RenderTarget = TextureRenderTarget->GameThread_GetRenderTargetResource();
         RenderTarget->ReadPixels(SurfData);
         
         void* TextureData = Texture->PlatformData->Mips[0].BulkData.Lock(LOCK_READ_WRITE);
         const int32 TextureDataSize = SurfData.Num() * 4;
         FMemory::Memcpy(TextureData, SurfData.GetData(), TextureDataSize);
         Texture->PlatformData->Mips[0].BulkData.Unlock();
         Texture->UpdateResource();
 
         // Free resources
         SurfData.Empty();
         TextureRenderTarget->ConditionalBeginDestroy();
         SlateWidget.Reset();
         WidgetRenderer.Reset();
 
         return Texture;
     }
     return NULL;
 }
```