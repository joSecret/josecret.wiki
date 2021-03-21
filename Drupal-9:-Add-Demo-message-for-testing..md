Code:  
`/**`  
`* Implements hook_preprocess_page().`  
`*/`  
`function hook_preprocess_page(&$variables) {`  
   `// Message example`  
   `\Drupal::messenger()->addMessage('Say something else');`  
   `\Drupal::messenger()->addError('Say something else Error');`  
   `\Drupal::messenger()->addStatus('Say something else Status');`  
   `\Drupal::messenger()->addWarning('Say something else Warning');`  
`}`